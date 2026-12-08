# Teardown runbook

Run this **only after our live presentation**. Open Cloud Shell (Bash) in the host's subscription and paste the whole block. It removes every Azure resource the project made, then prints the proof for screenshot 9.

```bash
RG=rg-cpsy300-project-team1
APP=fn-recipes-team1-1234
CA=ca-recipes-team1
LANGRES=lang-recipes-team1-1234
# 1 · AI Language: note its region, delete it, then purge it
#     (a deleted Language resource stays "soft-deleted" for 48 hours unless purged)
LANG_LOC=$(az cognitiveservices account show -g $RG -n $LANGRES --query location -o tsv)
az cognitiveservices account delete -g $RG -n $LANGRES
az cognitiveservices account purge -g $RG -n $LANGRES -l $LANG_LOC
# 2 · Bonus only: Key Vault - delete, then purge (remove the # to run these)
# az keyvault delete -n kv-team1-1234
# az keyvault purge -n kv-team1-1234
# az keyvault list-deleted -o table
# 3 · Everything else: the whole project resource group (5 to 15 minutes)
az group delete -n $RG --yes
# 4 · The proof (screenshot 9)
az group list -o table
az cognitiveservices account list-deleted -o table
```

## What each command removes

| Command | What it removes or does |
| --- | --- |
| `RG=…`, `APP=…`, `CA=…`, `LANGRES=…` | Nothing: they store our resource names so the commands below can use them. |
| `LANG_LOC=$(az cognitiveservices account show …)` | Nothing: it reads the Language resource's region, which the purge needs. |
| `az cognitiveservices account delete …` | Deletes the AI Language resource lang-recipes-team1-1234 (it then sits soft-deleted for 48 hours). |
| `az cognitiveservices account purge …` | Removes the soft-deleted Language resource for good, so its name and the subscription's free Language slot are released. |
| `az keyvault delete …` (bonus only) | Deletes the Key Vault and the GitHub client secret in it (soft-deleted). |
| `az keyvault purge …` (bonus only) | Removes the soft-deleted vault for good. |
| `az keyvault list-deleted -o table` (bonus only) | Removes nothing: shows the vault is no longer listed as deleted-but-recoverable. |
| `az group delete -n $RG --yes` | Deletes the resource group and everything left in it: the container app and its environment, the container registry and its images, the Function App and its storage account, the uploads storage account and its Event Grid system topic, Cosmos DB, Service Bus, Application Insights, and the gh-deploy identity with its role. Log lines already sent to a log workspace outside this group stay until its retention ends. |
| `az group list -o table` | Removes nothing: proves rg-cpsy300-project-team1 is gone (screenshot 9). |
| `az cognitiveservices account list-deleted -o table` | Removes nothing: proves no Language resource is waiting in soft-delete (screenshot 9). |

After the block: GitHub → Settings → Developer settings → OAuth Apps → **cpsy300-team1-signin** → Delete application (screenshot 10). Keep the repository.
