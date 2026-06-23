# Feature Tour

## Discover programs and categories

```bash
$ aws aws-community list-programs
```

```json
{
    "Programs": [
        {
            "ProgramName": "COMMUNITY_BUILDER",
            "Categories": [
                "AI Engineering",
                "Cloud Operations",
                "Containers",
                "Data",
                "Dev Tools",
                "Machine Learning",
                "Networking and Content Delivery",
                "Security",
                "Serverless"
            ]
        },
        {
            "ProgramName": "HERO",
            "Categories": [
                "AI Hero",
                "Community Hero",
                "Container Hero",
                "Data Hero",
                "DevTools Hero",
                "Security Hero",
                "Serverless Hero"
            ]
        }
    ]
}
```

## List Heroes

```bash
$ aws aws-community list-community-members --program HERO --max-results 5
```

```json
{
    "CommunityMembers": [
        {
            "Alias": "darrylr",
            "Name": "Darryl Ruggles",
            "Program": "HERO",
            "Category": "Serverless Hero",
            "Country": "CA"
        },
        {
            "Alias": "ricardoceci",
            "Name": "Ricardo Ceci",
            "Program": "HERO",
            "Category": "AI Hero",
            "Country": "AR"
        },
        {
            "Alias": "mkreder",
            "Name": "Matias Kreder [AWS Hero]",
            "Program": "HERO",
            "Category": "AI Hero",
            "Country": "AR"
        },
        {
            "Alias": "damiano",
            "Name": "Damiano Giorgi",
            "Program": "HERO",
            "Category": "AI Hero",
            "Country": "IT"
        },
        {
            "Alias": "gunnargrosch",
            "Name": "Gunnar Grosch",
            "Program": "HERO",
            "Category": "Serverless Hero",
            "Country": "SE"
        }
    ],
    "NextToken": "eyJvIjogNSwgInAiOiAiSEVSTyJ9"
}
```

## Filter by category and country

```bash
$ aws aws-community list-community-members \
    --program COMMUNITY_BUILDER \
    --category Data \
    --country FR
```

```json
{
    "CommunityMembers": [
        {
            "Alias": "jeromeguyon",
            "Name": "Jérôme GUYON",
            "Program": "COMMUNITY_BUILDER",
            "Category": "Data",
            "Country": "FR"
        }
    ]
}
```

## Get a member's full profile

```bash
$ aws aws-community get-community-member --alias jeromeguyon
```

```json
{
    "CommunityMember": {
        "Alias": "jeromeguyon",
        "Name": "Jérôme GUYON",
        "Bio": "",
        "AvatarUrl": "https://avatars.builderprofile.aws.dev/383rv69prRuFB7MPKUa4gnqROKU.webp",
        "Programs": [
            { "ProgramName": "COMMUNITY_BUILDER", "Category": "Data" }
        ],
        "Country": "FR",
        "LinkedInUrl": "https://www.linkedin.com/in/jeromeguyon/",
        "TwitterUrl": "",
        "BlogUrl": "",
        "GitHubUrl": ""
    }
}
```

## Standard AWS CLI features: `--output table` + `--query`

```bash
$ aws aws-community list-community-members \
    --program HERO --max-results 5 \
    --output table \
    --query 'CommunityMembers[].{Name:Name,Category:Category,Country:Country}'
```

```
------------------------------------------------------------
|                   ListCommunityMembers                   |
+------------------+----------+----------------------------+
|     Category     | Country  |           Name             |
+------------------+----------+----------------------------+
|  Serverless Hero |  CA      |  Darryl Ruggles            |
|  AI Hero         |  AR      |  Ricardo Ceci              |
|  AI Hero         |  AR      |  Matias Kreder [AWS Hero]  |
|  AI Hero         |  IT      |  Damiano Giorgi            |
|  Serverless Hero |  SE      |  Gunnar Grosch             |
+------------------+----------+----------------------------+
```

## Pagination with `--next-token`

```bash
$ aws aws-community list-community-members \
    --program HERO --max-results 2 \
    --next-token "eyJvIjogMiwgInAiOiAiSEVSTyJ9"
```

```json
{
    "CommunityMembers": [
        {
            "Alias": "mkreder",
            "Name": "Matias Kreder [AWS Hero]",
            "Program": "HERO",
            "Category": "AI Hero",
            "Country": "AR"
        },
        {
            "Alias": "damiano",
            "Name": "Damiano Giorgi",
            "Program": "HERO",
            "Category": "AI Hero",
            "Country": "IT"
        }
    ],
    "NextToken": "eyJvIjogNCwgInAiOiAiSEVSTyJ9"
}
```

## Python (boto3)

```python
import boto3

acs = boto3.client("aws-community", region_name="eu-west-1")

# List programs
programs = acs.list_programs()

# List with filters
response = acs.list_community_members(
    Program="HERO",
    Category="Serverless Hero",
    MaxResults=5
)

# Paginate
while True:
    for member in response["CommunityMembers"]:
        print(member["Name"])
    if "NextToken" not in response:
        break
    response = acs.list_community_members(
        Program="HERO",
        NextToken=response["NextToken"]
    )

# Get full profile
member = acs.get_community_member(Alias="jeromeguyon")
```
