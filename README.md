# Build Your Own AWS CLI Service

Turn any IAM-authenticated REST API into a **native AWS CLI / boto3 service** — with SigV4 signing, standard CLI flags, and zero client code.

This project demonstrates the pattern using a fictional **AWS Community Service** that queries real data from [builder.aws.com](https://builder.aws.com) about AWS Heroes and Community Builders.

```bash
# Works exactly like any AWS CLI command
aws aws-community list-programs
aws aws-community list-community-members --program HERO --category "Serverless Hero" --max-results 5
aws aws-community get-community-member --alias darrylr --output table
```

## How it Works

```
┌──────────────┐         ┌───────────────────────┐         ┌────────────────┐         ┌─────────────────────┐
│  AWS CLI /   │  SigV4  │  API Gateway (REST)   │  Proxy  │  Lambda        │  HTTPS  │ api.builder.aws.com │
│  boto3       │────────▶│  Auth: AWS_IAM        │────────▶│  (Python)      │────────▶│ (public API)        │
└──────────────┘         └───────────────────────┘         └────────────────┘         └─────────────────────┘
```

1. **API Gateway** with `AWS_IAM` auth verifies your SigV4 signature (no custom auth needed)
2. **Lambda** translates AWS-style requests into upstream API calls and formats the response
3. **Custom service model** (`service-2.json`) tells botocore how to construct and sign requests
4. **Custom endpoints** (`endpoints.json`) tells botocore where to send them

The result: your API gets all the standard AWS tooling for free — `--output table|json|yaml`, `--query` (JMESPath), `--profile`, `--region`, pagination, and the botocore Stubber for unit testing.

## Prerequisites

- AWS account with CLI configured
- Python 3.12+
- AWS CLI v2

## Deploy

```bash
# Deploy the stack
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name AWSCommunityService \
  --capabilities CAPABILITY_IAM

# Get the API Gateway endpoint from the stack outputs
API_ENDPOINT=$(aws cloudformation describe-stacks \
  --stack-name AWSCommunityService \
  --query 'Stacks[0].Outputs[?OutputKey==`Endpoint`].OutputValue' \
  --output text)

# Extract hostname and update endpoints.json
API_HOST=$(echo $API_ENDPOINT | sed 's|https://||' | cut -d'/' -f1)
sed -i.bak "s/REPLACE_WITH_ENDPOINT/$API_HOST/" models/endpoints.json && rm models/endpoints.json.bak
```

## Model Installation Methods

### Method A: Global install (persistent)

```bash
aws configure add-model \
  --service-model file://models/aws-community/2026-06-19/service-2.json \
  --service-name aws-community
```

This copies the model to `~/.aws/models/aws-community/2026-06-19/service-2.json`. However, `add-model` does **not** install `endpoints.json`, so you must pass the endpoint manually:

```bash
aws aws-community list-programs \
  --endpoint-url $API_ENDPOINT
```

Or set it at once via an environment variable:

```bash
export AWS_ENDPOINT_URL_ACS=$API_ENDPOINT
aws aws-community list-programs
```

### Method B: Project-local (no side-effects)

```bash
export AWS_DATA_PATH=./models/
aws aws-community list-programs
```

`AWS_DATA_PATH` tells botocore to look in your project's `models/` directory for **both** the service model and the `endpoints.json`. No files copied anywhere, no `--endpoint-url` needed.

> **Recommendation:** Use Method B. It's the only approach that provides full endpoint resolution without extra flags.

## Usage

### AWS CLI

```bash
# Discover programs and categories
aws aws-community list-programs

# List Heroes
aws aws-community list-community-members --program HERO

# Filter by category and country
aws aws-community list-community-members \
  --program COMMUNITY_BUILDER \
  --category Data \
  --country FR

# Get a member's full profile
aws aws-community get-community-member --alias jeromeguyon

# Use standard AWS CLI features
aws aws-community list-community-members --program HERO --output table --query 'CommunityMembers[].{Name:Name,Category:Category}'
```

### Python (boto3)

```python
import boto3

acs = boto3.client("aws-community")

# List programs
programs = acs.list_programs()

# List members with filters
response = acs.list_community_members(Program="HERO", Category="Serverless Hero", MaxResults=5)

# Paginate
while True:
    for member in response["CommunityMembers"]:
        print(member["Name"])
    if "NextToken" not in response:
        break
    response = acs.list_community_members(Program="HERO", NextToken=response["NextToken"])

# Get full profile
member = acs.get_community_member(Alias="jeromeguyon")
```

## Project Structure

```
├── cloudformation/
│   └── template.yaml          # API Gateway + Lambda (all inline)
├── models/
│   ├── endpoints.json         # Custom endpoint routing
│   └── aws-community/
│       └── 2026-06-19/
│           └── service-2.json # Botocore service model
└── README.md
```

## IAM Permissions

The calling identity needs permission to invoke the API Gateway:

```json
{
  "Effect": "Allow",
  "Action": "execute-api:Invoke",
  "Resource": "arn:aws:execute-api:AWS_REGION:ACCOUNT_ID:API_ID/Prod/*/*"
}
```

If you deployed the stack with your own credentials, you already have this access.

## Cleanup

```bash
aws cloudformation delete-stack --stack-name AWSCommunityService
```

## Key Concepts

| Concept | File | Purpose |
|---------|------|---------|
| Service model | `service-2.json` | Defines operations, inputs, outputs — botocore generates the client at runtime |
| Endpoints | `endpoints.json` | Maps service name → hostname for each region |
| `signingName: "execute-api"` | In metadata | Tells SigV4 to sign against API Gateway (not a custom service) |
| `protocol: "rest-json"` | In metadata | Request/response format |
| `endpointPrefix: "aws-community"` | In metadata | How botocore looks up the endpoint |

## Limitations & Caveats

- **`aws configure add-model` does not install `endpoints.json`** — botocore only reads custom endpoints from `AWS_DATA_PATH`, not from `~/.aws/models/`. Use Method B or pass `--endpoint-url` manually.
- **No shell tab-completion** — custom services don't get auto-completion for free. You'd need to write a custom completer or use `aws aws-community help` to discover commands.
- **Custom service models are undocumented** — the `service-2.json` format is an internal botocore structure. It works and has been stable for years, but AWS does not officially document or guarantee it as a public API.
- **No pagination at the CLI level** — botocore's auto-paginator requires a `paginators-1.json` model file. This demo uses manual `--next-token` passing instead.

## Credits

- Data sourced from the public [AWS Builder Community](https://builder.aws.com) directory
