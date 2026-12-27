# Azure role assignment template

The Bicep template in this directory assigns Azure roles at resource-group
scope. It does **not** create or deploy the MediLine application, App Service,
or database. For application deployment instructions, see the Azure App
Service section in the [root README](../README.md).

## Files

- `main.bicep` - Orchestrates the role-assignment module
- `roleAssignment.bicep` - Creates a resource-group role assignment
- `parameters.json` - Example deployment parameters; replace the placeholder
  principal IDs and role-assignment GUIDs before use

## Deploy role assignments

### Prerequisites

1. Azure CLI installed and authenticated, with permission to create role
   assignments:
   ```bash
   az login
   ```

2. Resource group created:
   ```bash
   az group create --name mediline-rg --location eastus
   ```

3. Update `parameters.json` with real values. Each `principalIds` entry must
   have a corresponding unique GUID in `roleAssignmentGuids`.
4. Deploy the role assignments:
   ```bash
   az deployment group create \
     --resource-group mediline-rg \
     --template-file infra/main.bicep \
     --parameters @infra/parameters.json
   ```

This template grants the Contributor role to each supplied principal. Use it
only when that access is intended; it is not required to deploy the Web App.

### Find a principal ID

To find a user's or service principal's object ID:

**For a user:**
```bash
az ad user show --id user@example.com --query id -o tsv
```

**For a service principal:**
```bash
az ad sp show --id /subscriptions/{subscription}/resourcegroups/{rg}/providers/microsoft.managedidentity/userassignedidentities/{identity-name} --query id -o tsv
```

**For a group:**
```bash
az ad group show --group "group-name" --query id -o tsv
```
