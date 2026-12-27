# Microsoft Graph API Outputs – Cetpa Infotech IAM

## 1. List All Users (Department & Job Title)
**Endpoint:** `GET https://graph.microsoft.com/v1.0/users?$select=displayName,userPrincipalName,department,jobTitle`

```json
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users(displayName,userPrincipalName,department,jobTitle)",
    "value": [
        {
            "displayName": "Amit Kumar",
            "userPrincipalName": "amit.intern@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        },
        {
            "displayName": "ayush",
            "userPrincipalName": "ayush@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        },
        {
            "displayName": "Cetpa BreakGlass",
            "userPrincipalName": "cetpa.breakglass@cloudpage70gmail.onmicrosoft.com",
            "department": "IT-Security",
            "jobTitle": "Emergency Admin"
        },
        {
            "displayName": "Cloud Page70",
            "userPrincipalName": "cloud.page70_gmail.com#EXT#@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        },
        {
            "displayName": "Neha Singh",
            "userPrincipalName": "neha.intern@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        },
        {
            "displayName": "Priya Verma",
            "userPrincipalName": "priya.trainer@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        },
        {
            "displayName": "Rahul Sharma",
            "userPrincipalName": "rahul.trainer@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        },
        {
            "displayName": "Vikas Gupta",
            "userPrincipalName": "vikas.hr@cloudpage70gmail.onmicrosoft.com",
            "department": null,
            "jobTitle": null
        }
    ]
}
```

## 2. List All Security Groups
**Endpoint:** `GET https://graph.microsoft.com/v1.0/groups?$select=displayName,securityEnabled`

```json
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#groups(displayName,securityEnabled)",
    "value": [
        {
            "displayName": "Admin",
            "securityEnabled": true
        },
        {
            "displayName": "GRP-Cetpa-IT-Support",
            "securityEnabled": true
        },
        {
            "displayName": "GRP-Cetpa-Trainers",
            "securityEnabled": true
        }
    ]
}
```

## 3. List Active Directory Admin Roles
**Endpoint:** `GET https://graph.microsoft.com/v1.0/directoryRoles?$select=displayName,description`

```json
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#directoryRoles(displayName,description)",
    "value": [
        {
            "displayName": "Global Administrator",
            "description": "Can manage all aspects of Microsoft Entra ID and Microsoft services that use Microsoft Entra identities."
        }
    ]
}
```

