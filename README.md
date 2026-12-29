# Official Fireblocks Python SDK
[![PyPI version](https://badge.fury.io/py/fireblocks.svg)](https://badge.fury.io/py/fireblocks)

The Fireblocks SDK allows developers to seamlessly integrate with the Fireblocks platform and perform a variety of operations, including managing vault accounts and executing transactions securely.

For detailed API documentation please refer to the [Fireblocks API Reference](https://developers.fireblocks.com/reference/).

## Requirements.

Python 3.11+

## Installation

To use the Fireblocks SDK, follow these steps:

### pip install

If the python package is hosted on a repository, you can install directly using:

```sh
pip install fireblocks
```

Then import the package:
```python
import fireblocks
```

### Setuptools

Install via [Setuptools](http://pypi.python.org/pypi/setuptools).

```sh
python setup.py install --user
```
(or `sudo python setup.py install` to install the package for all users)

Then import the package:
```python
import fireblocks
```

## Versioning

This SDK follows [semantic versioning](https://semver.org), with one exception: operations in the `ea` (Early Availability, EA) lifecycle state. EA operations are not generally available and may not be accessible to all customers. They can change or break before they reach GA.

## Usage

Please follow the [installation procedure](#installation) first.

### Initializing the SDK
You can initialize the Fireblocks SDK in two ways, either by setting environment variables or providing the parameters directly:

<p><strong>Using Environment Variables</strong><br>
You can initialize the SDK using environment variables from your .env file or by setting them programmatically:</p>

use bash commands to set environment variables:
```bash
export FIREBLOCKS_BASE_PATH="https://sandbox-api.fireblocks.io/v1"
export FIREBLOCKS_API_KEY="my-api-key"
export FIREBLOCKS_SECRET_KEY="my-secret-key"
```

```python
from fireblocks.client import Fireblocks

# Enter a context with an instance of the API client
with Fireblocks() as fireblocks:
    pass
```

<p><strong>Providing Local Variables</strong><br>

```python
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.base_path import BasePath


# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)
# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    pass
```

#### Signing with an external key (AWS KMS)
If your RSA key is held in AWS KMS (or another service that never exports the private key), pass an `api_auth_jwt_signer` instead of `secret_key`. The two options are mutually exclusive, and when `api_auth_jwt_signer` is set the SDK does not read `FIREBLOCKS_SECRET_KEY`.

The SDK builds the JWT signing input and hands it to your signer as `bytes`. The signer must return the **raw** RSASSA-PKCS1-v1_5 SHA-256 signature (512 bytes for an RSA-4096 key). Never return an empty signature: the SDK rejects anything that is not 512 bytes, and signer errors are raised to the caller unchanged.

KMS setup:
- Key spec `RSA_4096`, key usage `SIGN_VERIFY`.
- The application role needs only `kms:Sign` on the key.
- Call `Sign` with `MessageType="DIGEST"` over a local SHA-256 of the message, and `SigningAlgorithm="RSASSA_PKCS1_V1_5_SHA_256"`.

Creating the API user from an external key: the Console creates an API user from a CSR, and the CSR must be signed with the API user's private key. When that key is held in a KMS or HSM (AWS KMS, Google Cloud KMS, Azure Key Vault, and so on), the CSR has to be built from the key's public key and signed by that service. Upload it in the Console as usual, and use the API key you get back with the signer below.

```python
import hashlib
import boto3
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.base_path import BasePath

kms = boto3.client("kms")

def kms_signer(message: bytes) -> bytes:
    response = kms.sign(
        KeyId="arn:aws:kms:us-east-1:111122223333:key/my-key-id",
        Message=hashlib.sha256(message).digest(),
        MessageType="DIGEST",
        SigningAlgorithm="RSASSA_PKCS1_V1_5_SHA_256",
    )
    return response["Signature"]

configuration = ClientConfiguration(
    api_key="my-api-key",
    base_path=BasePath.Sandbox,
    api_auth_jwt_signer=kms_signer,
)

with Fireblocks(configuration) as fireblocks:
    pass
```

The signer is synchronous and is called once per request, on the worker thread that sends the request, so each request adds one KMS round trip. It may be called concurrently from parallel requests, so it must be thread-safe.


### Basic Api Examples
<p><strong>Creating a Vault Account</strong><br>
    To create a new vault account, you can use the following function:</p>

```python
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.base_path import BasePath
from fireblocks.models.create_vault_account_request import CreateVaultAccountRequest
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)
# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    create_vault_account_request: CreateVaultAccountRequest = CreateVaultAccountRequest(
                                    name='My First Vault Account',
                                    hidden_on_ui=False,
                                    auto_fuel=False
                                    )
    try:
        # Create a new vault account
        future = fireblocks.vaults.create_vault_account(create_vault_account_request=create_vault_account_request)
        api_response = future.result()  # Wait for the response
        print("The response of VaultsApi->create_vault_account:\n")
        pprint(api_response)
        # to print just the data:                pprint(api_response.data)
        # to print just the data in json format: pprint(api_response.data.to_json())
    except Exception as e:
        print("Exception when calling VaultsApi->create_vault_account: %s\n" % e)

```


<p><strong>Retrieving Vault Accounts</strong><br>
    To get a list of vault accounts, you can use the following function:</p>

```python
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.base_path import BasePath
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)
# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    try:
        # List vault accounts (Paginated)
        future = fireblocks.vaults.get_paged_vault_accounts()
        api_response = future.result()  # Wait for the response
        print("The response of VaultsApi->get_paged_vault_accounts:\n")
        pprint(api_response)
        # to print just the data:                pprint(api_response.data)
        # to print just the data in json format: pprint(api_response.data.to_json())
    except Exception as e:
        print("Exception when calling VaultsApi->get_paged_vault_accounts: %s\n" % e)
```

<p><strong>Creating a Transaction</strong><br>
    To make a transaction between vault accounts, you can use the following function:</p>

```python
from fireblocks.client import Fireblocks
from fireblocks.client_configuration import ClientConfiguration
from fireblocks.base_path import BasePath
from fireblocks.models.transaction_request import TransactionRequest
from fireblocks.models.destination_transfer_peer_path import DestinationTransferPeerPath
from fireblocks.models.source_transfer_peer_path import SourceTransferPeerPath
from fireblocks.models.transfer_peer_path_type import TransferPeerPathType
from fireblocks.models.transaction_request_amount import TransactionRequestAmount
from pprint import pprint

# load the secret key content from a file
with open('your_secret_key_file_path', 'r') as file:
    secret_key_value = file.read()

# build the configuration
configuration = ClientConfiguration(
        api_key="your_api_key",
        secret_key=secret_key_value,
        base_path=BasePath.Sandbox, # or set it directly to a string "https://sandbox-api.fireblocks.io/v1"
)
# Enter a context with an instance of the API client
with Fireblocks(configuration) as fireblocks:
    transaction_request: TransactionRequest = TransactionRequest(
        asset_id="ETH",
        amount=TransactionRequestAmount("0.1"),
        source=SourceTransferPeerPath(
            type=TransferPeerPathType.VAULT_ACCOUNT,
            id="0"
        ),
        destination=DestinationTransferPeerPath(
            type=TransferPeerPathType.VAULT_ACCOUNT,
            id="1"
        ),
        note="Your first transaction!"
    )
    # or you can use JSON approach:
    #
    # transaction_request: TransactionRequest = TransactionRequest.from_json(
    #     '{"note": "Your first transaction!", '
    #     '"assetId": "ETH", '
    #     '"source": {"type": "VAULT_ACCOUNT", "id": "0"}, '
    #     '"destination": {"type": "VAULT_ACCOUNT", "id": "1"}, '
    #     '"amount": "0.1"}'
    # )
    try:
        # Create a new transaction
        future = fireblocks.transactions.create_transaction(transaction_request=transaction_request)
        api_response = future.result()  # Wait for the response
        print("The response of TransactionsApi->create_transaction:\n")
        pprint(api_response)
        # to print just the data:                pprint(api_response.data)
        # to print just the data in json format: pprint(api_response.data.to_json())
    except Exception as e:
        print("Exception when calling TransactionsApi->create_transaction: %s\n" % e)
```

## API Lifecycle Warnings

When you call an operation that is not generally available, the SDK logs a warning
naming the operation and its lifecycle state. The state is read from a response
header, so it is always current - it does not depend on the SDK version you have
installed.

```
Operation 'create_transaction' is in EA (Early Availability) and is not generally available. It may change or break before it reaches GA.
```

Deprecated operations report their sunset date, and the replacement and migration
guide when the API provides them.

An operation that has been closed answers `410 Gone` to most callers and logs nothing.
If your account still has temporary access to it, calls that are served log a warning
saying so.

Warnings are emitted through the standard `logging` module at `WARNING` level under
their own logger, `fireblocks.lifecycle`, so you can silence them without also
silencing genuine SDK errors:

```python
import logging

logging.getLogger("fireblocks.lifecycle").setLevel(logging.ERROR)
```

Or suppress them entirely with an environment variable:

```shell
export FIREBLOCKS_SDK_SUPPRESS_LIFECYCLE_WARNING=1
```

You can also route them somewhere of your own:

```python
lifecycle_log = logging.getLogger("fireblocks.lifecycle")
lifecycle_log.addHandler(logging.FileHandler("lifecycle.log"))
lifecycle_log.propagate = False
```

## Documentation for API Endpoints

All URIs are relative to https://developers.fireblocks.com/reference/

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ApiUserApi* | [**create_api_user**](docs/ApiUserApi.md#create_api_user) | **POST** /management/api_users | Create API Key
*ApiUserApi* | [**get_api_users**](docs/ApiUserApi.md#get_api_users) | **GET** /management/api_users | Get API Keys
*ApiUserApi* | [**issue_api_user_pairing_token**](docs/ApiUserApi.md#issue_api_user_pairing_token) | **POST** /management/api_users/{userId}/pairing_token | Issue API user pairing token
*ApprovalsApi* | [**approve_approval**](docs/ApprovalsApi.md#approve_approval) | **POST** /approvals/{requestId}/approve | Approve an approval request
*ApprovalsApi* | [**create_approval_key**](docs/ApprovalsApi.md#create_approval_key) | **POST** /management/api_users/{userId}/approval_keys | Register an approval key
*ApprovalsApi* | [**delete_approval_key**](docs/ApprovalsApi.md#delete_approval_key) | **DELETE** /management/api_users/{userId}/approval_keys/{keyId} | Delete an approval key
*ApprovalsApi* | [**get_approval_by_id**](docs/ApprovalsApi.md#get_approval_by_id) | **GET** /approvals/{requestId} | Get a single approval request
*ApprovalsApi* | [**get_approval_keys**](docs/ApprovalsApi.md#get_approval_keys) | **GET** /management/api_users/{userId}/approval_keys | List approval keys
*ApprovalsApi* | [**get_approvals**](docs/ApprovalsApi.md#get_approvals) | **GET** /approvals | List approval requests
*ApprovalsApi* | [**reject_approval**](docs/ApprovalsApi.md#reject_approval) | **POST** /approvals/{requestId}/reject | Reject an approval request
*AuditLogsApi* | [**get_audit_logs**](docs/AuditLogsApi.md#get_audit_logs) | **GET** /management/audit_logs | Get audit logs
*BlockchainLinkApi* | [**activate_blockchain_link_chain**](docs/BlockchainLinkApi.md#activate_blockchain_link_chain) | **POST** /blockchain_link/blockchains/{blockchainId}/activate | Activate a blockchain (triggers activation workflow)
*BlockchainLinkApi* | [**create_blockchain_link_chain**](docs/BlockchainLinkApi.md#create_blockchain_link_chain) | **POST** /blockchain_link/blockchains | Create a new blockchain
*BlockchainLinkApi* | [**delete_blockchain_link_chain**](docs/BlockchainLinkApi.md#delete_blockchain_link_chain) | **DELETE** /blockchain_link/blockchains/{blockchainId} | Delete a blockchain
*BlockchainLinkApi* | [**get_blockchain_link_billing_info**](docs/BlockchainLinkApi.md#get_blockchain_link_billing_info) | **GET** /blockchain_link/blockchains/billing_info | Get tenant billing info
*BlockchainLinkApi* | [**get_blockchain_link_chain**](docs/BlockchainLinkApi.md#get_blockchain_link_chain) | **GET** /blockchain_link/blockchains/{blockchainId} | Get a blockchain by ID
*BlockchainLinkApi* | [**get_blockchain_link_test_wallet_address**](docs/BlockchainLinkApi.md#get_blockchain_link_test_wallet_address) | **GET** /blockchain_link/blockchains/test_wallet_address | Get the test wallet address
*BlockchainLinkApi* | [**list_blockchain_link_chains**](docs/BlockchainLinkApi.md#list_blockchain_link_chains) | **GET** /blockchain_link/blockchains | List blockchains with pagination and filtering
*BlockchainLinkApi* | [**trigger_blockchain_link_validation**](docs/BlockchainLinkApi.md#trigger_blockchain_link_validation) | **POST** /blockchain_link/blockchains/{blockchainId}/validate | Trigger validation workflow
*BlockchainLinkApi* | [**update_blockchain_link_chain**](docs/BlockchainLinkApi.md#update_blockchain_link_chain) | **PUT** /blockchain_link/blockchains/{blockchainId} | Update a blockchain
*BlockchainsAssetsApi* | [**get_asset**](docs/BlockchainsAssetsApi.md#get_asset) | **GET** /assets/{id} | Get an asset
*BlockchainsAssetsApi* | [**get_blockchain**](docs/BlockchainsAssetsApi.md#get_blockchain) | **GET** /blockchains/{id} | Get a Blockchain by ID
*BlockchainsAssetsApi* | [**get_supported_assets**](docs/BlockchainsAssetsApi.md#get_supported_assets) | **GET** /supported_assets | List assets (Legacy)
*BlockchainsAssetsApi* | [**list_assets**](docs/BlockchainsAssetsApi.md#list_assets) | **GET** /assets | List assets
*BlockchainsAssetsApi* | [**list_blockchains**](docs/BlockchainsAssetsApi.md#list_blockchains) | **GET** /blockchains | List blockchains
*BlockchainsAssetsApi* | [**register_new_asset**](docs/BlockchainsAssetsApi.md#register_new_asset) | **POST** /assets | Register an asset
*BlockchainsAssetsApi* | [**set_asset_price**](docs/BlockchainsAssetsApi.md#set_asset_price) | **POST** /assets/prices/{id} | Set asset price
*BlockchainsAssetsApi* | [**update_asset_user_metadata**](docs/BlockchainsAssetsApi.md#update_asset_user_metadata) | **PATCH** /assets/{id} | Update the user’s metadata for an asset
*CantonApi* | [**create_canton_call**](docs/CantonApi.md#create_canton_call) | **POST** /operations/canton/calls | Make a Canton call
*CantonApi* | [**get_canton_active_contracts**](docs/CantonApi.md#get_canton_active_contracts) | **POST** /operations/canton/active_contracts | Get active Canton contracts
*CantonApi* | [**respond_to_canton_offer**](docs/CantonApi.md#respond_to_canton_offer) | **POST** /operations/canton/offers/{offerId}/responses | Answer an offer
*ComplianceApi* | [**activate_ars_config**](docs/ComplianceApi.md#activate_ars_config) | **POST** /screening/ars/config/activate | Activate ARS (Address Registry Screening)
*ComplianceApi* | [**activate_byork_config**](docs/ComplianceApi.md#activate_byork_config) | **POST** /screening/byork/config/activate | Activate BYORK Light
*ComplianceApi* | [**add_address_registry_vault_opt_outs**](docs/ComplianceApi.md#add_address_registry_vault_opt_outs) | **POST** /address_registry/vaults | Add vault accounts to the address registry opt-out list
*ComplianceApi* | [**assign_vaults_to_legal_entity**](docs/ComplianceApi.md#assign_vaults_to_legal_entity) | **POST** /legal_entities/{legalEntityId}/vaults | Assign vault accounts to a legal entity
*ComplianceApi* | [**create_address_registry_proof_of_ownership**](docs/ComplianceApi.md#create_address_registry_proof_of_ownership) | **POST** /address_registry/proof_of_ownership_exports | Create a Proof of Ownership PDF for an address
*ComplianceApi* | [**create_counterparty_group**](docs/ComplianceApi.md#create_counterparty_group) | **POST** /counterparty_groups | Create a counterparty group
*ComplianceApi* | [**deactivate_ars_config**](docs/ComplianceApi.md#deactivate_ars_config) | **POST** /screening/ars/config/deactivate | Deactivate ARS (Address Registry Screening)
*ComplianceApi* | [**deactivate_byork_config**](docs/ComplianceApi.md#deactivate_byork_config) | **POST** /screening/byork/config/deactivate | Deactivate BYORK Light
*ComplianceApi* | [**delete_counterparty_group**](docs/ComplianceApi.md#delete_counterparty_group) | **DELETE** /counterparty_groups/{groupId} | Delete a counterparty group
*ComplianceApi* | [**delete_legal_entity**](docs/ComplianceApi.md#delete_legal_entity) | **DELETE** /legal_entities/{legalEntityId} | Delete a legal entity
*ComplianceApi* | [**get_address_registry_customer_participation_status**](docs/ComplianceApi.md#get_address_registry_customer_participation_status) | **GET** /address_registry/customer | Get your customer&#39;s address registry default
*ComplianceApi* | [**get_address_registry_tenant_participation_status**](docs/ComplianceApi.md#get_address_registry_tenant_participation_status) | **GET** /address_registry/tenant | Get address registry status for this workspace
*ComplianceApi* | [**get_address_registry_vault_opt_out**](docs/ComplianceApi.md#get_address_registry_vault_opt_out) | **GET** /address_registry/vaults/{vaultAccountId} | Get whether a vault account is opted out of the address registry
*ComplianceApi* | [**get_aml_post_screening_policy**](docs/ComplianceApi.md#get_aml_post_screening_policy) | **GET** /screening/aml/post_screening_policy | AML - View Post-Screening Policy
*ComplianceApi* | [**get_aml_screening_policy**](docs/ComplianceApi.md#get_aml_screening_policy) | **GET** /screening/aml/screening_policy | AML - View Screening Policy
*ComplianceApi* | [**get_byork_config**](docs/ComplianceApi.md#get_byork_config) | **GET** /screening/byork/config | Get BYORK Light configuration
*ComplianceApi* | [**get_byork_verdict**](docs/ComplianceApi.md#get_byork_verdict) | **GET** /screening/byork/verdict | Get BYORK Light verdict
*ComplianceApi* | [**get_counterparty_group**](docs/ComplianceApi.md#get_counterparty_group) | **GET** /counterparty_groups/{groupId} | Get a counterparty group
*ComplianceApi* | [**get_legal_entity**](docs/ComplianceApi.md#get_legal_entity) | **GET** /legal_entities/{legalEntityId} | Get a legal entity
*ComplianceApi* | [**get_legal_entity_for_address**](docs/ComplianceApi.md#get_legal_entity_for_address) | **GET** /address_registry/legal_entities/{address} | Look up legal entity by blockchain address
*ComplianceApi* | [**get_post_screening_policy**](docs/ComplianceApi.md#get_post_screening_policy) | **GET** /screening/travel_rule/post_screening_policy | Travel Rule - View Post-Screening Policy
*ComplianceApi* | [**get_screening_full_details**](docs/ComplianceApi.md#get_screening_full_details) | **GET** /screening/transaction/{txId} | Provides all the compliance details for the given screened transaction.
*ComplianceApi* | [**get_screening_policy**](docs/ComplianceApi.md#get_screening_policy) | **GET** /screening/travel_rule/screening_policy | Travel Rule - View Screening Policy
*ComplianceApi* | [**list_address_registry_vault_opt_outs**](docs/ComplianceApi.md#list_address_registry_vault_opt_outs) | **GET** /address_registry/vaults | List vault-level address registry opt-outs (paginated)
*ComplianceApi* | [**list_counterparty_groups**](docs/ComplianceApi.md#list_counterparty_groups) | **GET** /counterparty_groups | List counterparty groups
*ComplianceApi* | [**list_legal_entities**](docs/ComplianceApi.md#list_legal_entities) | **GET** /legal_entities | List legal entities (Paginated)
*ComplianceApi* | [**list_vaults_for_legal_entity**](docs/ComplianceApi.md#list_vaults_for_legal_entity) | **GET** /legal_entities/{legalEntityId}/vaults | List vault accounts for a legal entity (Paginated)
*ComplianceApi* | [**opt_in_address_registry_customer**](docs/ComplianceApi.md#opt_in_address_registry_customer) | **POST** /address_registry/customer | Opt your customer in to the address registry
*ComplianceApi* | [**opt_in_address_registry_tenant**](docs/ComplianceApi.md#opt_in_address_registry_tenant) | **POST** /address_registry/tenant | Opt this workspace in to the address registry
*ComplianceApi* | [**opt_out_address_registry_customer**](docs/ComplianceApi.md#opt_out_address_registry_customer) | **DELETE** /address_registry/customer | Opt your customer out of the address registry
*ComplianceApi* | [**opt_out_address_registry_tenant**](docs/ComplianceApi.md#opt_out_address_registry_tenant) | **DELETE** /address_registry/tenant | Opt this workspace out of the address registry
*ComplianceApi* | [**register_legal_entity**](docs/ComplianceApi.md#register_legal_entity) | **POST** /legal_entities | Register a new legal entity
*ComplianceApi* | [**remove_address_registry_vault_opt_out**](docs/ComplianceApi.md#remove_address_registry_vault_opt_out) | **DELETE** /address_registry/vaults/{vaultAccountId} | Remove a single vault account from the address registry opt-out list
*ComplianceApi* | [**remove_all_address_registry_vault_opt_outs**](docs/ComplianceApi.md#remove_all_address_registry_vault_opt_outs) | **DELETE** /address_registry/vaults | Remove all vault-level address registry opt-outs for the workspace
*ComplianceApi* | [**rescreen_rejected_transaction**](docs/ComplianceApi.md#rescreen_rejected_transaction) | **POST** /screening/transaction/{txId}/rescreen | Rescreen a rejected transaction
*ComplianceApi* | [**retry_rejected_transaction_bypass_screening_checks**](docs/ComplianceApi.md#retry_rejected_transaction_bypass_screening_checks) | **POST** /screening/transaction/{txId}/bypass_screening_policy | Bypass Screening Policy
*ComplianceApi* | [**set_aml_verdict**](docs/ComplianceApi.md#set_aml_verdict) | **POST** /screening/aml/verdict/manual | Set AML Verdict (BYORK Super Light)
*ComplianceApi* | [**set_byork_timeouts**](docs/ComplianceApi.md#set_byork_timeouts) | **PUT** /screening/byork/config/timeouts | Set BYORK Light timeouts
*ComplianceApi* | [**set_byork_verdict**](docs/ComplianceApi.md#set_byork_verdict) | **POST** /screening/byork/verdict | Set BYORK Light verdict
*ComplianceApi* | [**update_aml_screening_configuration**](docs/ComplianceApi.md#update_aml_screening_configuration) | **PUT** /screening/aml/policy_configuration | Update AML Configuration
*ComplianceApi* | [**update_counterparty_group**](docs/ComplianceApi.md#update_counterparty_group) | **PATCH** /counterparty_groups/{groupId} | Update a counterparty group
*ComplianceApi* | [**update_legal_entity**](docs/ComplianceApi.md#update_legal_entity) | **PUT** /legal_entities/{legalEntityId} | Update legal entity
*ComplianceApi* | [**update_screening_configuration**](docs/ComplianceApi.md#update_screening_configuration) | **PUT** /screening/configurations | Tenant - Screening Configuration
*ComplianceApi* | [**update_travel_rule_config**](docs/ComplianceApi.md#update_travel_rule_config) | **PUT** /screening/travel_rule/policy_configuration | Update Travel Rule Configuration
*ComplianceApi* | [**verify_address_registry_proof_of_ownership**](docs/ComplianceApi.md#verify_address_registry_proof_of_ownership) | **POST** /address_registry/proof_of_ownership_exports/verify | Verify a Proof of Ownership export
*ComplianceOrchestratorApi* | [**get_screening_result**](docs/ComplianceOrchestratorApi.md#get_screening_result) | **GET** /compliance/orchestrator/screenings/{screeningId} | Get a Compliance Orchestrator screening&#39;s result
*ComplianceOrchestratorApi* | [**get_workflow**](docs/ComplianceOrchestratorApi.md#get_workflow) | **GET** /compliance/orchestrator/workflows/{workflowId} | Get a Compliance Orchestrator workflow
*ComplianceOrchestratorApi* | [**trigger_screening**](docs/ComplianceOrchestratorApi.md#trigger_screening) | **POST** /compliance/orchestrator/screenings | Trigger a Compliance Orchestrator screening
*ComplianceOrchestratorApi* | [**update_workflow_status**](docs/ComplianceOrchestratorApi.md#update_workflow_status) | **PATCH** /compliance/orchestrator/workflows/{workflowId}/status | Update a Compliance Orchestrator workflow&#39;s status
*ComplianceScreeningConfigurationApi* | [**get_aml_screening_configuration**](docs/ComplianceScreeningConfigurationApi.md#get_aml_screening_configuration) | **GET** /screening/aml/policy_configuration | Get AML Screening Policy Configuration
*ComplianceScreeningConfigurationApi* | [**get_screening_configuration**](docs/ComplianceScreeningConfigurationApi.md#get_screening_configuration) | **GET** /screening/travel_rule/policy_configuration | Get Travel Rule Screening Policy Configuration
*ConnectedAccountsApi* | [**add_connected_account**](docs/ConnectedAccountsApi.md#add_connected_account) | **POST** /connected_accounts | Add a connected account
*ConnectedAccountsApi* | [**disconnect_connected_account**](docs/ConnectedAccountsApi.md#disconnect_connected_account) | **DELETE** /connected_accounts/{accountId} | Disconnect connected account
*ConnectedAccountsApi* | [**get_connected_account**](docs/ConnectedAccountsApi.md#get_connected_account) | **GET** /connected_accounts/{accountId} | Get connected account
*ConnectedAccountsApi* | [**get_connected_account_allowlist**](docs/ConnectedAccountsApi.md#get_connected_account_allowlist) | **GET** /connected_accounts/{accountId}/allowlist | Get allowlist for connected account
*ConnectedAccountsApi* | [**get_connected_account_allowlist_entry**](docs/ConnectedAccountsApi.md#get_connected_account_allowlist_entry) | **GET** /connected_accounts/{accountId}/allowlist/{allowlistId} | Get a single allowlist entry for a connected account
*ConnectedAccountsApi* | [**get_connected_account_balances**](docs/ConnectedAccountsApi.md#get_connected_account_balances) | **GET** /connected_accounts/{accountId}/balances | Get balances for an account
*ConnectedAccountsApi* | [**get_connected_account_rates**](docs/ConnectedAccountsApi.md#get_connected_account_rates) | **GET** /connected_accounts/{accountId}/rates | Get exchange rates for an account
*ConnectedAccountsApi* | [**get_connected_account_trading_pairs**](docs/ConnectedAccountsApi.md#get_connected_account_trading_pairs) | **GET** /connected_accounts/{accountId}/manifest/capabilities/trading/pairs | Get supported trading pairs for an account
*ConnectedAccountsApi* | [**get_connected_accounts**](docs/ConnectedAccountsApi.md#get_connected_accounts) | **GET** /connected_accounts | Get connected accounts
*ConnectedAccountsApi* | [**get_connected_accounts_credentials_public_key**](docs/ConnectedAccountsApi.md#get_connected_accounts_credentials_public_key) | **GET** /connected_accounts/credentials/public_key | Get public key to encrypt connected account credentials
*ConnectedAccountsApi* | [**rename_connected_account**](docs/ConnectedAccountsApi.md#rename_connected_account) | **POST** /connected_accounts/{accountId}/rename | Rename Connected Account
*ConnectedAccountsApi* | [**sync_connected_account_allowlist**](docs/ConnectedAccountsApi.md#sync_connected_account_allowlist) | **POST** /connected_accounts/{accountId}/allowlist/sync | Sync allowlist for connected account
*ConnectedAccountsApi* | [**update_connected_account_credentials**](docs/ConnectedAccountsApi.md#update_connected_account_credentials) | **POST** /connected_accounts/{accountId}/credentials | Update connected account credentials
*ConsoleUserApi* | [**create_console_user**](docs/ConsoleUserApi.md#create_console_user) | **POST** /management/users | Create console user
*ConsoleUserApi* | [**delete_console_user**](docs/ConsoleUserApi.md#delete_console_user) | **DELETE** /management/users/{id} | Request deletion of a console user
*ConsoleUserApi* | [**get_console_users**](docs/ConsoleUserApi.md#get_console_users) | **GET** /management/users | Get console users
*ContactsApi* | [**get_contacts**](docs/ContactsApi.md#get_contacts) | **GET** /contacts | List contacts
*ContractInteractionsApi* | [**decode_contract_data**](docs/ContractInteractionsApi.md#decode_contract_data) | **POST** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/decode | Decode a function call data, error, or event log
*ContractInteractionsApi* | [**get_contract_address**](docs/ContractInteractionsApi.md#get_contract_address) | **GET** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash} | Get contract address by transaction hash
*ContractInteractionsApi* | [**get_deployed_contract_abi**](docs/ContractInteractionsApi.md#get_deployed_contract_abi) | **GET** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions | Return deployed contract&#39;s ABI
*ContractInteractionsApi* | [**get_transaction_receipt**](docs/ContractInteractionsApi.md#get_transaction_receipt) | **GET** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash}/receipt | Get transaction receipt
*ContractInteractionsApi* | [**read_call_function**](docs/ContractInteractionsApi.md#read_call_function) | **POST** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/read | Call a read function on a deployed contract
*ContractInteractionsApi* | [**write_call_function**](docs/ContractInteractionsApi.md#write_call_function) | **POST** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/write | Call a write function on a deployed contract
*ContractTemplatesApi* | [**delete_contract_template_by_id**](docs/ContractTemplatesApi.md#delete_contract_template_by_id) | **DELETE** /tokenization/templates/{contractTemplateId} | Delete a contract template by id
*ContractTemplatesApi* | [**deploy_contract**](docs/ContractTemplatesApi.md#deploy_contract) | **POST** /tokenization/templates/{contractTemplateId}/deploy | Deploy contract
*ContractTemplatesApi* | [**get_constructor_by_contract_template_id**](docs/ContractTemplatesApi.md#get_constructor_by_contract_template_id) | **GET** /tokenization/templates/{contractTemplateId}/constructor | Return contract template&#39;s constructor
*ContractTemplatesApi* | [**get_contract_template_by_id**](docs/ContractTemplatesApi.md#get_contract_template_by_id) | **GET** /tokenization/templates/{contractTemplateId} | Return contract template by id
*ContractTemplatesApi* | [**get_contract_templates**](docs/ContractTemplatesApi.md#get_contract_templates) | **GET** /tokenization/templates | List all contract templates
*ContractTemplatesApi* | [**get_function_abi_by_contract_template_id**](docs/ContractTemplatesApi.md#get_function_abi_by_contract_template_id) | **GET** /tokenization/templates/{contractTemplateId}/function | Return contract template&#39;s function
*ContractTemplatesApi* | [**get_supported_blockchains_by_template_id**](docs/ContractTemplatesApi.md#get_supported_blockchains_by_template_id) | **GET** /tokenization/templates/{contractTemplateId}/supported_blockchains | Get supported blockchains for the template
*ContractTemplatesApi* | [**upload_contract_template**](docs/ContractTemplatesApi.md#upload_contract_template) | **POST** /tokenization/templates | Upload contract template
*ContractsApi* | [**add_contract_asset**](docs/ContractsApi.md#add_contract_asset) | **POST** /contracts/{contractId}/{assetId} | Add an asset to a whitelisted contract
*ContractsApi* | [**create_contract**](docs/ContractsApi.md#create_contract) | **POST** /contracts | Add a contract
*ContractsApi* | [**delete_contract**](docs/ContractsApi.md#delete_contract) | **DELETE** /contracts/{contractId} | Delete a contract
*ContractsApi* | [**delete_contract_asset**](docs/ContractsApi.md#delete_contract_asset) | **DELETE** /contracts/{contractId}/{assetId} | Delete an asset from a whitelisted contract
*ContractsApi* | [**get_contract**](docs/ContractsApi.md#get_contract) | **GET** /contracts/{contractId} | Find a Specific Whitelisted Contract
*ContractsApi* | [**get_contract_asset**](docs/ContractsApi.md#get_contract_asset) | **GET** /contracts/{contractId}/{assetId} | Find a whitelisted contract&#39;s asset
*ContractsApi* | [**get_contracts**](docs/ContractsApi.md#get_contracts) | **GET** /contracts | List Whitelisted Contracts
*CosignersApi* | [**add_cosigner**](docs/CosignersApi.md#add_cosigner) | **POST** /cosigners | Add cosigner
*CosignersApi* | [**get_cosigner**](docs/CosignersApi.md#get_cosigner) | **GET** /cosigners/{cosignerId} | Get cosigner
*CosignersApi* | [**get_cosigner_api_user**](docs/CosignersApi.md#get_cosigner_api_user) | **GET** /cosigners/{cosignerId}/api_users/{apiUserId} | Get API user
*CosignersApi* | [**get_cosigner_api_user_request_status**](docs/CosignersApi.md#get_cosigner_api_user_request_status) | **GET** /cosigners/{cosignerId}/api_users/{apiUserId}/{requestId} | Get API user request status
*CosignersApi* | [**get_cosigner_api_users**](docs/CosignersApi.md#get_cosigner_api_users) | **GET** /cosigners/{cosignerId}/api_users | Get all API users
*CosignersApi* | [**get_cosigner_version**](docs/CosignersApi.md#get_cosigner_version) | **GET** /cosigners/{cosignerId}/version | Get cosigner version
*CosignersApi* | [**get_cosigners**](docs/CosignersApi.md#get_cosigners) | **GET** /cosigners | Get all cosigners
*CosignersApi* | [**pair_cosigner_api_user**](docs/CosignersApi.md#pair_cosigner_api_user) | **PUT** /cosigners/{cosignerId}/api_users/{apiUserId} | Pair API user
*CosignersApi* | [**rename_cosigner**](docs/CosignersApi.md#rename_cosigner) | **PATCH** /cosigners/{cosignerId} | Rename cosigner
*CosignersApi* | [**unpair_cosigner_api_user**](docs/CosignersApi.md#unpair_cosigner_api_user) | **DELETE** /cosigners/{cosignerId}/api_users/{apiUserId} | Unpair API user
*CosignersApi* | [**update_cosigner_api_user_callback_handler**](docs/CosignersApi.md#update_cosigner_api_user_callback_handler) | **PATCH** /cosigners/{cosignerId}/api_users/{apiUserId} | Update API user callback handler
*DeployedContractsApi* | [**add_contract_abi**](docs/DeployedContractsApi.md#add_contract_abi) | **POST** /tokenization/contracts/abi | Save contract ABI
*DeployedContractsApi* | [**fetch_contract_abi**](docs/DeployedContractsApi.md#fetch_contract_abi) | **POST** /tokenization/contracts/fetch_abi | Fetch the contract ABI
*DeployedContractsApi* | [**get_deployed_contract_by_address**](docs/DeployedContractsApi.md#get_deployed_contract_by_address) | **GET** /tokenization/contracts/{assetId}/{contractAddress} | Return deployed contract data
*DeployedContractsApi* | [**get_deployed_contract_by_id**](docs/DeployedContractsApi.md#get_deployed_contract_by_id) | **GET** /tokenization/contracts/{id} | Return deployed contract data by id
*DeployedContractsApi* | [**get_deployed_contracts**](docs/DeployedContractsApi.md#get_deployed_contracts) | **GET** /tokenization/contracts | List deployed contracts data
*EarnApi* | [**approve_terms_of_service**](docs/EarnApi.md#approve_terms_of_service) | **POST** /earn/providers/approve_terms_of_service | Approve earn provider terms of service
*EarnApi* | [**create_earn_action**](docs/EarnApi.md#create_earn_action) | **POST** /earn/actions | Create and execute a lending action (deposit or withdraw)
*EarnApi* | [**get_earn_action**](docs/EarnApi.md#get_earn_action) | **GET** /earn/actions/{id} | Get a single earn lending action
*EarnApi* | [**get_earn_actions**](docs/EarnApi.md#get_earn_actions) | **GET** /earn/actions | List earn lending actions
*EarnApi* | [**get_earn_opportunities**](docs/EarnApi.md#get_earn_opportunities) | **GET** /earn/opportunities | Get list of earn opportunities
*EarnApi* | [**get_earn_positions**](docs/EarnApi.md#get_earn_positions) | **GET** /earn/positions | Get list of earn positions
*EarnApi* | [**get_earn_providers**](docs/EarnApi.md#get_earn_providers) | **GET** /earn/providers | Get list of earn providers
*EmbeddedWalletsApi* | [**add_embedded_wallet_asset**](docs/EmbeddedWalletsApi.md#add_embedded_wallet_asset) | **POST** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Add asset to account
*EmbeddedWalletsApi* | [**assign_embedded_wallet**](docs/EmbeddedWalletsApi.md#assign_embedded_wallet) | **POST** /ncw/wallets/{walletId}/assign | Assign a wallet
*EmbeddedWalletsApi* | [**create_embedded_wallet**](docs/EmbeddedWalletsApi.md#create_embedded_wallet) | **POST** /ncw/wallets | Create a new wallet
*EmbeddedWalletsApi* | [**create_embedded_wallet_account**](docs/EmbeddedWalletsApi.md#create_embedded_wallet_account) | **POST** /ncw/wallets/{walletId}/accounts | Create a new account
*EmbeddedWalletsApi* | [**get_embedded_wallet**](docs/EmbeddedWalletsApi.md#get_embedded_wallet) | **GET** /ncw/wallets/{walletId} | Get a wallet
*EmbeddedWalletsApi* | [**get_embedded_wallet_account**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_account) | **GET** /ncw/wallets/{walletId}/accounts/{accountId} | Get a account
*EmbeddedWalletsApi* | [**get_embedded_wallet_addresses**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_addresses) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/addresses | Retrieve asset addresses
*EmbeddedWalletsApi* | [**get_embedded_wallet_asset**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_asset) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Retrieve asset
*EmbeddedWalletsApi* | [**get_embedded_wallet_asset_balance**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_asset_balance) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Retrieve asset balance
*EmbeddedWalletsApi* | [**get_embedded_wallet_assets**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_assets) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets | Retrieve assets
*EmbeddedWalletsApi* | [**get_embedded_wallet_device**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_device) | **GET** /ncw/wallets/{walletId}/devices/{deviceId} | Get Embedded Wallet Device
*EmbeddedWalletsApi* | [**get_embedded_wallet_device_setup_state**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_device_setup_state) | **GET** /ncw/wallets/{walletId}/devices/{deviceId}/setup_status | Get device key setup state
*EmbeddedWalletsApi* | [**get_embedded_wallet_devices_paginated**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_devices_paginated) | **GET** /ncw/wallets/{walletId}/devices_paginated | Get registered devices - paginated
*EmbeddedWalletsApi* | [**get_embedded_wallet_latest_backup**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_latest_backup) | **GET** /ncw/wallets/{walletId}/backup/latest | Get wallet Latest Backup details
*EmbeddedWalletsApi* | [**get_embedded_wallet_public_key_info_for_address**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_public_key_info_for_address) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/{change}/{addressIndex}/public_key_info | Get the public key of an asset
*EmbeddedWalletsApi* | [**get_embedded_wallet_setup_status**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_setup_status) | **GET** /ncw/wallets/{walletId}/setup_status | Get wallet key setup state
*EmbeddedWalletsApi* | [**get_embedded_wallet_supported_assets**](docs/EmbeddedWalletsApi.md#get_embedded_wallet_supported_assets) | **GET** /ncw/wallets/supported_assets | Retrieve supported assets
*EmbeddedWalletsApi* | [**get_embedded_wallets**](docs/EmbeddedWalletsApi.md#get_embedded_wallets) | **GET** /ncw/wallets | List wallets
*EmbeddedWalletsApi* | [**get_public_key_info_for_address_ncw**](docs/EmbeddedWalletsApi.md#get_public_key_info_for_address_ncw) | **GET** /ncw/{walletId}/accounts/{accountId}/{assetId}/{change}/{addressIndex}/public_key_info | Get the public key of an asset
*EmbeddedWalletsApi* | [**get_public_key_info_ncw**](docs/EmbeddedWalletsApi.md#get_public_key_info_ncw) | **GET** /ncw/wallets/{walletId}/public_key_info | Get the public key for a derivation path
*EmbeddedWalletsApi* | [**refresh_embedded_wallet_asset_balance**](docs/EmbeddedWalletsApi.md#refresh_embedded_wallet_asset_balance) | **PUT** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Refresh asset balance
*EmbeddedWalletsApi* | [**update_embedded_wallet_device_status**](docs/EmbeddedWalletsApi.md#update_embedded_wallet_device_status) | **PATCH** /ncw/wallets/{walletId}/devices/{deviceId}/status | Update device status
*EmbeddedWalletsApi* | [**update_embedded_wallet_status**](docs/EmbeddedWalletsApi.md#update_embedded_wallet_status) | **PATCH** /ncw/wallets/{walletId}/status | Update wallet status
*ExchangeAccountsApi* | [**add_exchange_account**](docs/ExchangeAccountsApi.md#add_exchange_account) | **POST** /exchange_accounts | Add an exchange account
*ExchangeAccountsApi* | [**convert_assets**](docs/ExchangeAccountsApi.md#convert_assets) | **POST** /exchange_accounts/{exchangeAccountId}/convert | Convert exchange account funds
*ExchangeAccountsApi* | [**get_exchange_account**](docs/ExchangeAccountsApi.md#get_exchange_account) | **GET** /exchange_accounts/{exchangeAccountId} | Get a specific exchange account
*ExchangeAccountsApi* | [**get_exchange_account_asset**](docs/ExchangeAccountsApi.md#get_exchange_account_asset) | **GET** /exchange_accounts/{exchangeAccountId}/{assetId} | Get an asset for an exchange account
*ExchangeAccountsApi* | [**get_exchange_accounts_credentials_public_key**](docs/ExchangeAccountsApi.md#get_exchange_accounts_credentials_public_key) | **GET** /exchange_accounts/credentials_public_key | Get public key to encrypt exchange credentials
*ExchangeAccountsApi* | [**get_paged_exchange_accounts**](docs/ExchangeAccountsApi.md#get_paged_exchange_accounts) | **GET** /exchange_accounts/paged | List connected exchange accounts
*ExchangeAccountsApi* | [**internal_transfer**](docs/ExchangeAccountsApi.md#internal_transfer) | **POST** /exchange_accounts/{exchangeAccountId}/internal_transfer | Internal transfer for exchange accounts
*ExternalWalletsApi* | [**add_asset_to_external_wallet**](docs/ExternalWalletsApi.md#add_asset_to_external_wallet) | **POST** /external_wallets/{walletId}/{assetId} | Add an asset to an external wallet.
*ExternalWalletsApi* | [**create_external_wallet**](docs/ExternalWalletsApi.md#create_external_wallet) | **POST** /external_wallets | Create an external wallet
*ExternalWalletsApi* | [**delete_external_wallet**](docs/ExternalWalletsApi.md#delete_external_wallet) | **DELETE** /external_wallets/{walletId} | Delete an external wallet
*ExternalWalletsApi* | [**get_external_wallet**](docs/ExternalWalletsApi.md#get_external_wallet) | **GET** /external_wallets/{walletId} | Find an external wallet
*ExternalWalletsApi* | [**get_external_wallet_asset**](docs/ExternalWalletsApi.md#get_external_wallet_asset) | **GET** /external_wallets/{walletId}/{assetId} | Get an asset from an external wallet
*ExternalWalletsApi* | [**get_external_wallets**](docs/ExternalWalletsApi.md#get_external_wallets) | **GET** /external_wallets | List external wallets
*ExternalWalletsApi* | [**remove_asset_from_external_wallet**](docs/ExternalWalletsApi.md#remove_asset_from_external_wallet) | **DELETE** /external_wallets/{walletId}/{assetId} | Delete an asset from an external wallet
*ExternalWalletsApi* | [**set_external_wallet_customer_ref_id**](docs/ExternalWalletsApi.md#set_external_wallet_customer_ref_id) | **POST** /external_wallets/{walletId}/set_customer_ref_id | Set an AML customer reference ID for an external wallet
*FiatAccountsApi* | [**deposit_funds_from_linked_dda**](docs/FiatAccountsApi.md#deposit_funds_from_linked_dda) | **POST** /fiat_accounts/{accountId}/deposit_from_linked_dda | Deposit funds from DDA
*FiatAccountsApi* | [**get_fiat_account**](docs/FiatAccountsApi.md#get_fiat_account) | **GET** /fiat_accounts/{accountId} | Find a specific fiat account
*FiatAccountsApi* | [**get_fiat_accounts**](docs/FiatAccountsApi.md#get_fiat_accounts) | **GET** /fiat_accounts | List fiat accounts
*FiatAccountsApi* | [**redeem_funds_to_linked_dda**](docs/FiatAccountsApi.md#redeem_funds_to_linked_dda) | **POST** /fiat_accounts/{accountId}/redeem_to_linked_dda | Redeem funds to DDA
*GasStationsApi* | [**get_gas_station_by_asset_id**](docs/GasStationsApi.md#get_gas_station_by_asset_id) | **GET** /gas_station/{assetId} | Get gas station settings by asset
*GasStationsApi* | [**get_gas_station_info**](docs/GasStationsApi.md#get_gas_station_info) | **GET** /gas_station | Get gas station settings
*GasStationsApi* | [**update_gas_station_configuration**](docs/GasStationsApi.md#update_gas_station_configuration) | **PUT** /gas_station/configuration | Edit gas station settings
*GasStationsApi* | [**update_gas_station_configuration_by_asset_id**](docs/GasStationsApi.md#update_gas_station_configuration_by_asset_id) | **PUT** /gas_station/configuration/{assetId} | Edit gas station settings for an asset
*GenieApi* | [**create_genie_session**](docs/GenieApi.md#create_genie_session) | **POST** /genie/sessions | Create a Genie session
*GenieApi* | [**send_genie_message**](docs/GenieApi.md#send_genie_message) | **POST** /genie/sessions/{sessionId}/messages | Send a message to a Genie session
*InternalWalletsApi* | [**create_internal_wallet**](docs/InternalWalletsApi.md#create_internal_wallet) | **POST** /internal_wallets | Create an internal wallet
*InternalWalletsApi* | [**create_internal_wallet_asset**](docs/InternalWalletsApi.md#create_internal_wallet_asset) | **POST** /internal_wallets/{walletId}/{assetId} | Add an asset to an internal wallet
*InternalWalletsApi* | [**delete_internal_wallet**](docs/InternalWalletsApi.md#delete_internal_wallet) | **DELETE** /internal_wallets/{walletId} | Delete an internal wallet
*InternalWalletsApi* | [**delete_internal_wallet_asset**](docs/InternalWalletsApi.md#delete_internal_wallet_asset) | **DELETE** /internal_wallets/{walletId}/{assetId} | Delete a whitelisted address
*InternalWalletsApi* | [**get_internal_wallet**](docs/InternalWalletsApi.md#get_internal_wallet) | **GET** /internal_wallets/{walletId} | Get assets for internal wallet
*InternalWalletsApi* | [**get_internal_wallet_asset**](docs/InternalWalletsApi.md#get_internal_wallet_asset) | **GET** /internal_wallets/{walletId}/{assetId} | Get an asset from an internal wallet
*InternalWalletsApi* | [**get_internal_wallet_assets_paginated**](docs/InternalWalletsApi.md#get_internal_wallet_assets_paginated) | **GET** /internal_wallets/{walletId}/assets | List assets in an internal wallet (Paginated)
*InternalWalletsApi* | [**get_internal_wallets**](docs/InternalWalletsApi.md#get_internal_wallets) | **GET** /internal_wallets | List internal wallets
*InternalWalletsApi* | [**set_customer_ref_id_for_internal_wallet**](docs/InternalWalletsApi.md#set_customer_ref_id_for_internal_wallet) | **POST** /internal_wallets/{walletId}/set_customer_ref_id | Set an AML/KYT customer reference ID for internal wallet
*InvestApi* | [**get_invest_eligibility**](docs/InvestApi.md#get_invest_eligibility) | **GET** /invest/eligibility | Get list of invest eligibility verdicts
*InvestApi* | [**get_invest_position**](docs/InvestApi.md#get_invest_position) | **GET** /invest/positions/{positionId} | Get an invest position
*InvestApi* | [**get_invest_positions**](docs/InvestApi.md#get_invest_positions) | **GET** /invest/positions | Get list of invest positions
*InvestApi* | [**get_invest_product**](docs/InvestApi.md#get_invest_product) | **GET** /invest/products/{productId} | Get an invest product
*InvestApi* | [**get_invest_product_nav**](docs/InvestApi.md#get_invest_product_nav) | **GET** /invest/products/{productId}/nav | Get the latest net asset value of an invest product
*InvestApi* | [**get_invest_products**](docs/InvestApi.md#get_invest_products) | **GET** /invest/products | Get list of invest products
*InvestApi* | [**get_invest_providers**](docs/InvestApi.md#get_invest_providers) | **GET** /invest/providers | Get list of invest providers
*KeyLinkApi* | [**create_bulk_signing_keys**](docs/KeyLinkApi.md#create_bulk_signing_keys) | **POST** /key_link/signing_keys/bulk | Register signing keys in bulk
*KeyLinkApi* | [**create_signing_key**](docs/KeyLinkApi.md#create_signing_key) | **POST** /key_link/signing_keys | Add a new signing key
*KeyLinkApi* | [**create_validation_key**](docs/KeyLinkApi.md#create_validation_key) | **POST** /key_link/validation_keys | Add a new validation key
*KeyLinkApi* | [**disable_validation_key**](docs/KeyLinkApi.md#disable_validation_key) | **PATCH** /key_link/validation_keys/{keyId} | Disables a validation key
*KeyLinkApi* | [**get_bulk_signing_keys_job**](docs/KeyLinkApi.md#get_bulk_signing_keys_job) | **GET** /key_link/signing_keys/bulk/jobs/{jobId} | Get a bulk registration job
*KeyLinkApi* | [**get_bulk_signing_keys_jobs**](docs/KeyLinkApi.md#get_bulk_signing_keys_jobs) | **GET** /key_link/signing_keys/bulk/jobs | Get bulk registration jobs
*KeyLinkApi* | [**get_signing_key**](docs/KeyLinkApi.md#get_signing_key) | **GET** /key_link/signing_keys/{keyId} | Get a signing key by &#x60;keyId&#x60;
*KeyLinkApi* | [**get_signing_keys_list**](docs/KeyLinkApi.md#get_signing_keys_list) | **GET** /key_link/signing_keys | Get list of signing keys
*KeyLinkApi* | [**get_validation_key**](docs/KeyLinkApi.md#get_validation_key) | **GET** /key_link/validation_keys/{keyId} | Get a validation key by &#x60;keyId&#x60;
*KeyLinkApi* | [**get_validation_keys_list**](docs/KeyLinkApi.md#get_validation_keys_list) | **GET** /key_link/validation_keys | Get list of registered validation keys
*KeyLinkApi* | [**revoke_validation_key**](docs/KeyLinkApi.md#revoke_validation_key) | **POST** /key_link/validation_keys/{keyId}/revoke | Revokes a validation key
*KeyLinkApi* | [**set_agent_id**](docs/KeyLinkApi.md#set_agent_id) | **PATCH** /key_link/signing_keys/{keyId}/agent_user_id | Set agent user id
*KeyLinkApi* | [**update_signing_key**](docs/KeyLinkApi.md#update_signing_key) | **PATCH** /key_link/signing_keys/{keyId} | Modify the signing keyId
*KeysApi* | [**get_mpc_keys_list**](docs/KeysApi.md#get_mpc_keys_list) | **GET** /keys/mpc/list | Get list of mpc keys
*KeysApi* | [**get_mpc_keys_list_by_user**](docs/KeysApi.md#get_mpc_keys_list_by_user) | **GET** /keys/mpc/list/{userId} | Get list of mpc keys by &#x60;userId&#x60;
*NFTsApi* | [**get_nft**](docs/NFTsApi.md#get_nft) | **GET** /nfts/tokens/{id} | List token data by ID
*NFTsApi* | [**get_nfts**](docs/NFTsApi.md#get_nfts) | **GET** /nfts/tokens | List tokens by IDs
*NFTsApi* | [**get_ownership_tokens**](docs/NFTsApi.md#get_ownership_tokens) | **GET** /nfts/ownership/tokens | List all owned tokens (paginated)
*NFTsApi* | [**list_owned_collections**](docs/NFTsApi.md#list_owned_collections) | **GET** /nfts/ownership/collections | List owned collections (paginated)
*NFTsApi* | [**list_owned_tokens**](docs/NFTsApi.md#list_owned_tokens) | **GET** /nfts/ownership/assets | List all distinct owned tokens (paginated)
*NFTsApi* | [**refresh_nft_metadata**](docs/NFTsApi.md#refresh_nft_metadata) | **PUT** /nfts/tokens/{id} | Refresh token metadata
*NFTsApi* | [**update_ownership_tokens**](docs/NFTsApi.md#update_ownership_tokens) | **PUT** /nfts/ownership/tokens | Refresh vault account tokens
*NFTsApi* | [**update_token_ownership_status**](docs/NFTsApi.md#update_token_ownership_status) | **PUT** /nfts/ownership/tokens/{id}/status | Update token ownership status
*NFTsApi* | [**update_tokens_ownership_spam**](docs/NFTsApi.md#update_tokens_ownership_spam) | **PUT** /nfts/ownership/tokens/spam | Update tokens ownership spam property
*NFTsApi* | [**update_tokens_ownership_status**](docs/NFTsApi.md#update_tokens_ownership_status) | **PUT** /nfts/ownership/tokens/status | Update tokens ownership status
*NetworkConnectionsApi* | [**check_third_party_routing**](docs/NetworkConnectionsApi.md#check_third_party_routing) | **GET** /network_connections/{connectionId}/is_third_party_routing/{assetType} | Retrieve third-party network routing validation
*NetworkConnectionsApi* | [**create_network_connection**](docs/NetworkConnectionsApi.md#create_network_connection) | **POST** /network_connections | Create a new network connection
*NetworkConnectionsApi* | [**create_network_id**](docs/NetworkConnectionsApi.md#create_network_id) | **POST** /network_ids | Creates a new Network ID
*NetworkConnectionsApi* | [**delete_network_connection**](docs/NetworkConnectionsApi.md#delete_network_connection) | **DELETE** /network_connections/{connectionId} | Delete a network connection by ID
*NetworkConnectionsApi* | [**delete_network_id**](docs/NetworkConnectionsApi.md#delete_network_id) | **DELETE** /network_ids/{networkId} | Delete specific network ID.
*NetworkConnectionsApi* | [**get_network**](docs/NetworkConnectionsApi.md#get_network) | **GET** /network_connections/{connectionId} | Get a network connection
*NetworkConnectionsApi* | [**get_network_connections**](docs/NetworkConnectionsApi.md#get_network_connections) | **GET** /network_connections | List network connections
*NetworkConnectionsApi* | [**get_network_id**](docs/NetworkConnectionsApi.md#get_network_id) | **GET** /network_ids/{networkId} | Return specific network ID.
*NetworkConnectionsApi* | [**get_network_ids**](docs/NetworkConnectionsApi.md#get_network_ids) | **GET** /network_ids | Get all network IDs
*NetworkConnectionsApi* | [**get_routing_policy_asset_groups**](docs/NetworkConnectionsApi.md#get_routing_policy_asset_groups) | **GET** /network_ids/routing_policy_asset_groups | Return all enabled routing policy asset groups
*NetworkConnectionsApi* | [**search_network_ids**](docs/NetworkConnectionsApi.md#search_network_ids) | **GET** /network_ids/search | Get both local IDs and discoverable remote IDs
*NetworkConnectionsApi* | [**set_network_id_discoverability**](docs/NetworkConnectionsApi.md#set_network_id_discoverability) | **PATCH** /network_ids/{networkId}/set_discoverability | Update network ID&#39;s discoverability.
*NetworkConnectionsApi* | [**set_network_id_name**](docs/NetworkConnectionsApi.md#set_network_id_name) | **PATCH** /network_ids/{networkId}/set_name | Update network ID&#39;s name.
*NetworkConnectionsApi* | [**set_network_id_routing_policy**](docs/NetworkConnectionsApi.md#set_network_id_routing_policy) | **PATCH** /network_ids/{networkId}/set_routing_policy | Update network id routing policy.
*NetworkConnectionsApi* | [**set_routing_policy**](docs/NetworkConnectionsApi.md#set_routing_policy) | **PATCH** /network_connections/{connectionId}/set_routing_policy | Update network connection routing policy.
*OTAApi* | [**get_ota_status**](docs/OTAApi.md#get_ota_status) | **GET** /management/ota | Returns current OTA status
*OTAApi* | [**set_ota_status**](docs/OTAApi.md#set_ota_status) | **PUT** /management/ota | Enable or disable transactions to OTA
*OffExchangesApi* | [**add_off_exchange**](docs/OffExchangesApi.md#add_off_exchange) | **POST** /off_exchange/add | Add Collateral
*OffExchangesApi* | [**get_off_exchange_collateral_accounts**](docs/OffExchangesApi.md#get_off_exchange_collateral_accounts) | **GET** /off_exchange/collateral_accounts/{mainExchangeAccountId} | Find a specific collateral exchange account
*OffExchangesApi* | [**get_off_exchange_settlement_transactions**](docs/OffExchangesApi.md#get_off_exchange_settlement_transactions) | **GET** /off_exchange/settlements/transactions | Get Settlements Transactions
*OffExchangesApi* | [**remove_off_exchange**](docs/OffExchangesApi.md#remove_off_exchange) | **POST** /off_exchange/remove | Remove Collateral
*OffExchangesApi* | [**settle_off_exchange_trades**](docs/OffExchangesApi.md#settle_off_exchange_trades) | **POST** /off_exchange/settlements/trader | Create Settlement for a Trader
*OnchainDataApi* | [**get_access_registry_current_state**](docs/OnchainDataApi.md#get_access_registry_current_state) | **GET** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/list | Get the current state of addresses in an access registry
*OnchainDataApi* | [**get_access_registry_summary**](docs/OnchainDataApi.md#get_access_registry_summary) | **GET** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/summary | Summary of access registry state
*OnchainDataApi* | [**get_active_roles_for_contract**](docs/OnchainDataApi.md#get_active_roles_for_contract) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/roles | List of active roles for a given contract address and base asset ID
*OnchainDataApi* | [**get_contract_balance_history**](docs/OnchainDataApi.md#get_contract_balance_history) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract
*OnchainDataApi* | [**get_contract_balances_summary**](docs/OnchainDataApi.md#get_contract_balances_summary) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/summary | Get summary for the token contract
*OnchainDataApi* | [**get_contract_total_supply**](docs/OnchainDataApi.md#get_contract_total_supply) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/total_supply | Get historical total supply data for a contract
*OnchainDataApi* | [**get_latest_balances_for_contract**](docs/OnchainDataApi.md#get_latest_balances_for_contract) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/balances | Get latest balances for all addresses holding tokens from a contract
*OnchainDataApi* | [**get_onchain_transactions**](docs/OnchainDataApi.md#get_onchain_transactions) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/transactions | Fetch onchain transactions for a contract
*PaymentsPayoutApi* | [**create_payout**](docs/PaymentsPayoutApi.md#create_payout) | **POST** /payments/payout | Create a payout instruction set
*PaymentsPayoutApi* | [**execute_payout_action**](docs/PaymentsPayoutApi.md#execute_payout_action) | **POST** /payments/payout/{payoutId}/actions/execute | Execute a payout instruction set
*PaymentsPayoutApi* | [**get_payout**](docs/PaymentsPayoutApi.md#get_payout) | **GET** /payments/payout/{payoutId} | Get the status of a payout instruction set
*PolicyEditorV2Api* | [**get_active_policy**](docs/PolicyEditorV2Api.md#get_active_policy) | **GET** /policy/active_policy | Get the active policy and its validation by policy type
*PolicyEditorV2Api* | [**get_draft**](docs/PolicyEditorV2Api.md#get_draft) | **GET** /policy/draft | Get the active draft by policy type
*PolicyEditorV2Api* | [**get_draft_read_only**](docs/PolicyEditorV2Api.md#get_draft_read_only) | **GET** /policy/draft/read_only | Get the current draft without starting an edit session
*PolicyEditorV2Api* | [**get_policy_rule_quota**](docs/PolicyEditorV2Api.md#get_policy_rule_quota) | **POST** /policy/rules/quota | Calculate the AOT quota for a policy rule
*PolicyEditorV2Api* | [**publish_draft**](docs/PolicyEditorV2Api.md#publish_draft) | **POST** /policy/draft | Send publish request for a certain draft id
*PolicyEditorV2Api* | [**update_draft**](docs/PolicyEditorV2Api.md#update_draft) | **PUT** /policy/draft | Update the draft with a new set of rules by policy types
*ReportsApi* | [**create_report**](docs/ReportsApi.md#create_report) | **POST** /reports | Create a report
*ReportsApi* | [**get_report**](docs/ReportsApi.md#get_report) | **GET** /reports/{reportId} | Get report status
*ReportsApi* | [**list_reports**](docs/ReportsApi.md#list_reports) | **GET** /reports | List reports
*ResetDeviceApi* | [**reset_device**](docs/ResetDeviceApi.md#reset_device) | **POST** /management/users/{id}/reset_device | Resets device
*SecurityPostureManagementApi* | [**get_security_finding_by_id**](docs/SecurityPostureManagementApi.md#get_security_finding_by_id) | **GET** /security/fspm/findings/{id} | Get a FSPM security finding by ID
*SecurityPostureManagementApi* | [**get_security_findings**](docs/SecurityPostureManagementApi.md#get_security_findings) | **GET** /security/fspm/findings | Get FSPM security findings
*SecurityPostureManagementApi* | [**update_security_finding_by_id**](docs/SecurityPostureManagementApi.md#update_security_finding_by_id) | **PATCH** /security/fspm/findings/{id} | Update a FSPM security finding by ID
*SmartTransferApi* | [**approve_dv_p_ticket_term**](docs/SmartTransferApi.md#approve_dv_p_ticket_term) | **PUT** /smart_transfers/{ticketId}/terms/{termId}/dvp/approve | Set funding source and approval
*SmartTransferApi* | [**cancel_ticket**](docs/SmartTransferApi.md#cancel_ticket) | **PUT** /smart-transfers/{ticketId}/cancel | Cancel Ticket
*SmartTransferApi* | [**create_ticket**](docs/SmartTransferApi.md#create_ticket) | **POST** /smart-transfers | Create Ticket
*SmartTransferApi* | [**create_ticket_term**](docs/SmartTransferApi.md#create_ticket_term) | **POST** /smart-transfers/{ticketId}/terms | Create leg (term)
*SmartTransferApi* | [**find_ticket_by_id**](docs/SmartTransferApi.md#find_ticket_by_id) | **GET** /smart-transfers/{ticketId} | Search Ticket by ID
*SmartTransferApi* | [**find_ticket_term_by_id**](docs/SmartTransferApi.md#find_ticket_term_by_id) | **GET** /smart-transfers/{ticketId}/terms/{termId} | Get Smart Transfer ticket term
*SmartTransferApi* | [**fulfill_ticket**](docs/SmartTransferApi.md#fulfill_ticket) | **PUT** /smart-transfers/{ticketId}/fulfill | Fund ticket manually
*SmartTransferApi* | [**fund_dvp_ticket**](docs/SmartTransferApi.md#fund_dvp_ticket) | **PUT** /smart_transfers/{ticketId}/dvp/fund | Fund dvp ticket
*SmartTransferApi* | [**fund_ticket_term**](docs/SmartTransferApi.md#fund_ticket_term) | **PUT** /smart-transfers/{ticketId}/terms/{termId}/fund | Define funding source
*SmartTransferApi* | [**get_smart_transfer_statistic**](docs/SmartTransferApi.md#get_smart_transfer_statistic) | **GET** /smart_transfers/statistic | Get smart transfers statistic
*SmartTransferApi* | [**get_smart_transfer_user_groups**](docs/SmartTransferApi.md#get_smart_transfer_user_groups) | **GET** /smart-transfers/settings/user-groups | Get user group
*SmartTransferApi* | [**manually_fund_ticket_term**](docs/SmartTransferApi.md#manually_fund_ticket_term) | **PUT** /smart-transfers/{ticketId}/terms/{termId}/manually-fund | Manually add term transaction
*SmartTransferApi* | [**remove_ticket_term**](docs/SmartTransferApi.md#remove_ticket_term) | **DELETE** /smart-transfers/{ticketId}/terms/{termId} | Delete ticket leg (term)
*SmartTransferApi* | [**search_tickets**](docs/SmartTransferApi.md#search_tickets) | **GET** /smart-transfers | Find Ticket
*SmartTransferApi* | [**set_external_ref_id**](docs/SmartTransferApi.md#set_external_ref_id) | **PUT** /smart-transfers/{ticketId}/external-id | Add external ref. ID
*SmartTransferApi* | [**set_ticket_expiration**](docs/SmartTransferApi.md#set_ticket_expiration) | **PUT** /smart-transfers/{ticketId}/expires-in | Set expiration
*SmartTransferApi* | [**set_user_groups**](docs/SmartTransferApi.md#set_user_groups) | **POST** /smart-transfers/settings/user-groups | Set user group
*SmartTransferApi* | [**submit_ticket**](docs/SmartTransferApi.md#submit_ticket) | **PUT** /smart-transfers/{ticketId}/submit | Submit ticket
*SmartTransferApi* | [**update_ticket_term**](docs/SmartTransferApi.md#update_ticket_term) | **PUT** /smart-transfers/{ticketId}/terms/{termId} | Update ticket leg (term)
*StakingApi* | [**approve_terms_of_service_by_provider_id**](docs/StakingApi.md#approve_terms_of_service_by_provider_id) | **POST** /staking/providers/{providerId}/approveTermsOfService | Approve provider terms of service
*StakingApi* | [**claim_rewards**](docs/StakingApi.md#claim_rewards) | **POST** /staking/chains/{chainDescriptor}/claim_rewards | Claim accrued rewards
*StakingApi* | [**consolidate**](docs/StakingApi.md#consolidate) | **POST** /staking/chains/{chainDescriptor}/consolidate | Consolidate staking positions (ETH validator consolidation)
*StakingApi* | [**get_all_delegations**](docs/StakingApi.md#get_all_delegations) | **GET** /staking/positions | List staking positions
*StakingApi* | [**get_chain_info**](docs/StakingApi.md#get_chain_info) | **GET** /staking/chains/{chainDescriptor}/chainInfo | Get chain-level staking parameters
*StakingApi* | [**get_chains**](docs/StakingApi.md#get_chains) | **GET** /staking/chains | List supported staking chains
*StakingApi* | [**get_delegation_by_id**](docs/StakingApi.md#get_delegation_by_id) | **GET** /staking/positions/{id} | Get position details
*StakingApi* | [**get_position_related_transactions**](docs/StakingApi.md#get_position_related_transactions) | **GET** /staking/positions/{id}/related_transactions | List related transactions for a position
*StakingApi* | [**get_positions**](docs/StakingApi.md#get_positions) | **GET** /staking/positions_paginated | List staking positions (Paginated)
*StakingApi* | [**get_providers**](docs/StakingApi.md#get_providers) | **GET** /staking/providers | List staking providers
*StakingApi* | [**get_summary**](docs/StakingApi.md#get_summary) | **GET** /staking/positions/summary | Get positions summary
*StakingApi* | [**get_summary_by_vault**](docs/StakingApi.md#get_summary_by_vault) | **GET** /staking/positions/summary/vaults | Get positions summary by vault
*StakingApi* | [**merge_stake_accounts**](docs/StakingApi.md#merge_stake_accounts) | **POST** /staking/chains/{chainDescriptor}/merge | Merge staking positions
*StakingApi* | [**split**](docs/StakingApi.md#split) | **POST** /staking/chains/{chainDescriptor}/split | Split a staking position
*StakingApi* | [**stake**](docs/StakingApi.md#stake) | **POST** /staking/chains/{chainDescriptor}/stake | Initiate or add to existing stake
*StakingApi* | [**unstake**](docs/StakingApi.md#unstake) | **POST** /staking/chains/{chainDescriptor}/unstake | Initiate unstake
*StakingApi* | [**withdraw**](docs/StakingApi.md#withdraw) | **POST** /staking/chains/{chainDescriptor}/withdraw | Withdraw staked funds
*TRLinkApi* | [**assess_tr_link_travel_rule_requirement**](docs/TRLinkApi.md#assess_tr_link_travel_rule_requirement) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/assess | Assess Travel Rule requirement
*TRLinkApi* | [**cancel_tr_link_trm**](docs/TRLinkApi.md#cancel_tr_link_trm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/cancel | Cancel Travel Rule Message
*TRLinkApi* | [**connect_tr_link_integration**](docs/TRLinkApi.md#connect_tr_link_integration) | **PUT** /screening/trlink/customers/integration/{customerIntegrationId} | Connect customer integration
*TRLinkApi* | [**create_tr_link_customer**](docs/TRLinkApi.md#create_tr_link_customer) | **POST** /screening/trlink/customers | Create customer
*TRLinkApi* | [**create_tr_link_integration**](docs/TRLinkApi.md#create_tr_link_integration) | **POST** /screening/trlink/customers/integration | Create customer integration
*TRLinkApi* | [**create_tr_link_manual_decision**](docs/TRLinkApi.md#create_tr_link_manual_decision) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/transactions/{txId}/manual_decision | Manual decision for missing TRM
*TRLinkApi* | [**create_tr_link_trm**](docs/TRLinkApi.md#create_tr_link_trm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm | Create Travel Rule Message
*TRLinkApi* | [**delete_tr_link_customer**](docs/TRLinkApi.md#delete_tr_link_customer) | **DELETE** /screening/trlink/customers/{customerId} | Delete customer
*TRLinkApi* | [**disconnect_tr_link_integration**](docs/TRLinkApi.md#disconnect_tr_link_integration) | **DELETE** /screening/trlink/customers/integration/{customerIntegrationId} | Disconnect customer integration
*TRLinkApi* | [**get_tr_link_customer_by_id**](docs/TRLinkApi.md#get_tr_link_customer_by_id) | **GET** /screening/trlink/customers/{customerId} | Get customer by ID
*TRLinkApi* | [**get_tr_link_customer_integration_by_id**](docs/TRLinkApi.md#get_tr_link_customer_integration_by_id) | **GET** /screening/trlink/customers/{customerId}/integrations/{customerIntegrationId} | Get customer integration by ID
*TRLinkApi* | [**get_tr_link_customer_integrations**](docs/TRLinkApi.md#get_tr_link_customer_integrations) | **GET** /screening/trlink/customers/{customerId}/integrations | Get customer integrations
*TRLinkApi* | [**get_tr_link_customers**](docs/TRLinkApi.md#get_tr_link_customers) | **GET** /screening/trlink/customers | Get all customers
*TRLinkApi* | [**get_tr_link_integration_public_key**](docs/TRLinkApi.md#get_tr_link_integration_public_key) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/public_key | Get public key for PII encryption
*TRLinkApi* | [**get_tr_link_manual_decision**](docs/TRLinkApi.md#get_tr_link_manual_decision) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/transactions/{txId}/manual_decision | Get manual decision for missing TRM
*TRLinkApi* | [**get_tr_link_partners**](docs/TRLinkApi.md#get_tr_link_partners) | **GET** /screening/trlink/partners | List available TRSupport partners
*TRLinkApi* | [**get_tr_link_policy**](docs/TRLinkApi.md#get_tr_link_policy) | **GET** /screening/trlink/policy | Get TRLink policy
*TRLinkApi* | [**get_tr_link_supported_asset**](docs/TRLinkApi.md#get_tr_link_supported_asset) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/assets/{assetId} | Get supported asset by ID
*TRLinkApi* | [**get_tr_link_trm_by_id**](docs/TRLinkApi.md#get_tr_link_trm_by_id) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId} | Get TRM by ID
*TRLinkApi* | [**get_tr_link_trm_required_actions**](docs/TRLinkApi.md#get_tr_link_trm_required_actions) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/required_actions | Get required actions for a TRM
*TRLinkApi* | [**get_tr_link_vasp_by_id**](docs/TRLinkApi.md#get_tr_link_vasp_by_id) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/vasps/{vaspId} | Get VASP by ID
*TRLinkApi* | [**list_tr_link_supported_assets**](docs/TRLinkApi.md#list_tr_link_supported_assets) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/assets | List supported assets
*TRLinkApi* | [**list_tr_link_vasps**](docs/TRLinkApi.md#list_tr_link_vasps) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/vasps | List VASPs
*TRLinkApi* | [**redirect_tr_link_trm**](docs/TRLinkApi.md#redirect_tr_link_trm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/redirect | Redirect Travel Rule Message
*TRLinkApi* | [**resolve_action_tr_link_trm**](docs/TRLinkApi.md#resolve_action_tr_link_trm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/resolve_action | Resolve action for a TRM
*TRLinkApi* | [**set_tr_link_destination_travel_rule_message_id**](docs/TRLinkApi.md#set_tr_link_destination_travel_rule_message_id) | **POST** /screening/trlink/transaction/{txId}/destination/travel_rule_message_id | Set destination travel rule message ID
*TRLinkApi* | [**set_tr_link_transaction_travel_rule_message_id**](docs/TRLinkApi.md#set_tr_link_transaction_travel_rule_message_id) | **POST** /screening/trlink/transaction/{txId}/travel_rule_message_id | Set transaction travel rule message ID
*TRLinkApi* | [**test_tr_link_integration_connection**](docs/TRLinkApi.md#test_tr_link_integration_connection) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/test_connection | Test connection
*TRLinkApi* | [**update_tr_link_customer**](docs/TRLinkApi.md#update_tr_link_customer) | **PUT** /screening/trlink/customers/{customerId} | Update customer
*TagsApi* | [**create_tag**](docs/TagsApi.md#create_tag) | **POST** /tags | Create a new tag
*TagsApi* | [**delete_tag**](docs/TagsApi.md#delete_tag) | **DELETE** /tags/{tagId} | Delete a tag
*TagsApi* | [**get_approval_request**](docs/TagsApi.md#get_approval_request) | **GET** /tags/approval_requests/{id} | Get an approval request by id
*TagsApi* | [**get_tag**](docs/TagsApi.md#get_tag) | **GET** /tags/{tagId} | Get a tag
*TagsApi* | [**get_tags**](docs/TagsApi.md#get_tags) | **GET** /tags | Get list of tags
*TagsApi* | [**get_tags_settings**](docs/TagsApi.md#get_tags_settings) | **GET** /tags_settings | Get workspace tag settings
*TagsApi* | [**update_auto_approve_protected_tags_on_vault_creation**](docs/TagsApi.md#update_auto_approve_protected_tags_on_vault_creation) | **PUT** /tags_settings/auto_approve_protected_tags_on_vault_creation | Update automatic approval of protected tags
*TagsApi* | [**update_tag**](docs/TagsApi.md#update_tag) | **PATCH** /tags/{tagId} | Update a tag
*TempoApi* | [**create_tempo_transfer**](docs/TempoApi.md#create_tempo_transfer) | **POST** /operations/tempo/transfer | Create a Tempo transfer transaction
*TokenizationApi* | [**burn_collection_token**](docs/TokenizationApi.md#burn_collection_token) | **POST** /tokenization/collections/{id}/tokens/burn | Burn tokens
*TokenizationApi* | [**create_new_collection**](docs/TokenizationApi.md#create_new_collection) | **POST** /tokenization/collections | Create a new collection
*TokenizationApi* | [**deactivate_and_unlink_adapters**](docs/TokenizationApi.md#deactivate_and_unlink_adapters) | **DELETE** /tokenization/multichain/bridge/layerzero | Remove LayerZero adapters
*TokenizationApi* | [**deploy_and_link_adapters**](docs/TokenizationApi.md#deploy_and_link_adapters) | **POST** /tokenization/multichain/bridge/layerzero | Deploy LayerZero adapters
*TokenizationApi* | [**fetch_collection_token_details**](docs/TokenizationApi.md#fetch_collection_token_details) | **GET** /tokenization/collections/{id}/tokens/{tokenId} | Get collection token details
*TokenizationApi* | [**get_collection_by_id**](docs/TokenizationApi.md#get_collection_by_id) | **GET** /tokenization/collections/{id} | Get a collection by id
*TokenizationApi* | [**get_deployable_address**](docs/TokenizationApi.md#get_deployable_address) | **POST** /tokenization/multichain/deterministic_address | Get deterministic address for contract deployment
*TokenizationApi* | [**get_layer_zero_dvn_config**](docs/TokenizationApi.md#get_layer_zero_dvn_config) | **GET** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/dvns | Get LayerZero DVN configuration
*TokenizationApi* | [**get_layer_zero_peers**](docs/TokenizationApi.md#get_layer_zero_peers) | **GET** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/peers | Get LayerZero peers
*TokenizationApi* | [**get_linked_collections**](docs/TokenizationApi.md#get_linked_collections) | **GET** /tokenization/collections | Get collections
*TokenizationApi* | [**get_linked_token**](docs/TokenizationApi.md#get_linked_token) | **GET** /tokenization/tokens/{id} | Return a linked token
*TokenizationApi* | [**get_linked_tokens**](docs/TokenizationApi.md#get_linked_tokens) | **GET** /tokenization/tokens | List all linked tokens
*TokenizationApi* | [**get_linked_tokens_count**](docs/TokenizationApi.md#get_linked_tokens_count) | **GET** /tokenization/tokens/count | Get the total count of linked tokens
*TokenizationApi* | [**get_token_access_registry_addresses**](docs/TokenizationApi.md#get_token_access_registry_addresses) | **GET** /tokenization/access_registries/{id}/addresses | Get current state of addresses in an access registry
*TokenizationApi* | [**get_token_access_registry_summary**](docs/TokenizationApi.md#get_token_access_registry_summary) | **GET** /tokenization/access_registries/{id}/summary | Get summary of an access registry
*TokenizationApi* | [**get_token_balance_for_account**](docs/TokenizationApi.md#get_token_balance_for_account) | **GET** /tokenization/tokens/{id}/balances/{accountAddress} | Get the latest balance for a specific account
*TokenizationApi* | [**get_token_balance_history**](docs/TokenizationApi.md#get_token_balance_history) | **GET** /tokenization/tokens/{id}/balances/{accountAddress}/history | Get balance history for a specific account
*TokenizationApi* | [**get_token_balances**](docs/TokenizationApi.md#get_token_balances) | **GET** /tokenization/tokens/{id}/balances | Get latest balances for all holders of a token
*TokenizationApi* | [**get_token_contract_summary**](docs/TokenizationApi.md#get_token_contract_summary) | **GET** /tokenization/tokens/{id}/summary | Get onchain summary for a token
*TokenizationApi* | [**get_token_events**](docs/TokenizationApi.md#get_token_events) | **GET** /tokenization/tokens/{id}/events | Get onchain events for a token
*TokenizationApi* | [**get_token_rbac**](docs/TokenizationApi.md#get_token_rbac) | **GET** /tokenization/tokens/{id}/rbac | Get active RBAC roles for a token
*TokenizationApi* | [**get_token_total_supply**](docs/TokenizationApi.md#get_token_total_supply) | **GET** /tokenization/tokens/{id}/total_supply | Get historical total supply for a token
*TokenizationApi* | [**get_token_transactions**](docs/TokenizationApi.md#get_token_transactions) | **GET** /tokenization/tokens/{id}/transactions | Get onchain transactions for a token
*TokenizationApi* | [**get_token_transfers**](docs/TokenizationApi.md#get_token_transfers) | **GET** /tokenization/tokens/{id}/transfers | Get onchain transfers for a token
*TokenizationApi* | [**issue_new_token**](docs/TokenizationApi.md#issue_new_token) | **POST** /tokenization/tokens | Issue a new token
*TokenizationApi* | [**issue_token_multi_chain**](docs/TokenizationApi.md#issue_token_multi_chain) | **POST** /tokenization/multichain/tokens | Issue a token on one or more blockchains
*TokenizationApi* | [**link**](docs/TokenizationApi.md#link) | **POST** /tokenization/tokens/link | Link a contract
*TokenizationApi* | [**mint_collection_token**](docs/TokenizationApi.md#mint_collection_token) | **POST** /tokenization/collections/{id}/tokens/mint | Mint tokens
*TokenizationApi* | [**re_issue_token_multi_chain**](docs/TokenizationApi.md#re_issue_token_multi_chain) | **POST** /tokenization/multichain/reissue/token/{tokenLinkId} | Reissue a multichain token
*TokenizationApi* | [**remove_layer_zero_peers**](docs/TokenizationApi.md#remove_layer_zero_peers) | **DELETE** /tokenization/multichain/bridge/layerzero/config/peers | Remove LayerZero peers
*TokenizationApi* | [**set_layer_zero_dvn_config**](docs/TokenizationApi.md#set_layer_zero_dvn_config) | **POST** /tokenization/multichain/bridge/layerzero/config/dvns | Set LayerZero DVN configuration
*TokenizationApi* | [**set_layer_zero_peers**](docs/TokenizationApi.md#set_layer_zero_peers) | **POST** /tokenization/multichain/bridge/layerzero/config/peers | Set LayerZero peers
*TokenizationApi* | [**unlink**](docs/TokenizationApi.md#unlink) | **DELETE** /tokenization/tokens/{id} | Unlink a token
*TokenizationApi* | [**unlink_collection**](docs/TokenizationApi.md#unlink_collection) | **DELETE** /tokenization/collections/{id} | Delete a collection link
*TokenizationApi* | [**validate_layer_zero_channel_config**](docs/TokenizationApi.md#validate_layer_zero_channel_config) | **GET** /tokenization/multichain/bridge/layerzero/validate | Validate LayerZero channel configuration
*TradingApi* | [**create_order**](docs/TradingApi.md#create_order) | **POST** /trading/orders | Create an order
*TradingApi* | [**create_quote**](docs/TradingApi.md#create_quote) | **POST** /trading/quotes | Create a quote
*TradingApi* | [**fetch_all_offers**](docs/TradingApi.md#fetch_all_offers) | **POST** /trading/offers | Get all offers
*TradingApi* | [**fetch_rates**](docs/TradingApi.md#fetch_rates) | **POST** /trading/rates | Get rates
*TradingApi* | [**get_order**](docs/TradingApi.md#get_order) | **GET** /trading/orders/{orderId} | Get order details
*TradingApi* | [**get_order_requirements**](docs/TradingApi.md#get_order_requirements) | **GET** /trading/orders/{orderId}/requirement | Get order requirement details for an order
*TradingApi* | [**get_orders**](docs/TradingApi.md#get_orders) | **GET** /trading/orders | Get orders
*TradingApi* | [**get_trading_pairs**](docs/TradingApi.md#get_trading_pairs) | **GET** /trading/pairs | Get trading pairs
*TradingApi* | [**get_trading_provider_by_id**](docs/TradingApi.md#get_trading_provider_by_id) | **GET** /trading/providers/{providerId} | Get trading provider by ID
*TradingApi* | [**get_trading_providers**](docs/TradingApi.md#get_trading_providers) | **GET** /trading/providers | Get providers
*TradingApi* | [**submit_order_requirements**](docs/TradingApi.md#submit_order_requirements) | **POST** /trading/orders/{orderId}/requirement/data | Submit a response to an order requirement
*TradingApi* | [**upload_order_requirement_file**](docs/TradingApi.md#upload_order_requirement_file) | **POST** /trading/orders/{orderId}/requirement/file | Upload a file for an order requirement
*TransactionsApi* | [**cancel_transaction**](docs/TransactionsApi.md#cancel_transaction) | **POST** /transactions/{txId}/cancel | Cancel a transaction
*TransactionsApi* | [**create_transaction**](docs/TransactionsApi.md#create_transaction) | **POST** /transactions | Create a new transaction
*TransactionsApi* | [**drop_transaction**](docs/TransactionsApi.md#drop_transaction) | **POST** /transactions/{txId}/drop | Drop ETH (EVM) transaction by ID
*TransactionsApi* | [**estimate_network_fee**](docs/TransactionsApi.md#estimate_network_fee) | **GET** /estimate_network_fee | Estimate the required fee for an asset
*TransactionsApi* | [**estimate_transaction_fee**](docs/TransactionsApi.md#estimate_transaction_fee) | **POST** /transactions/estimate_fee | Estimate transaction fee
*TransactionsApi* | [**freeze_transaction**](docs/TransactionsApi.md#freeze_transaction) | **POST** /transactions/{txId}/freeze | Freeze a transaction
*TransactionsApi* | [**get_transaction**](docs/TransactionsApi.md#get_transaction) | **GET** /transactions/{txId} | Get a specific transaction by Fireblocks transaction ID
*TransactionsApi* | [**get_transaction_by_external_id**](docs/TransactionsApi.md#get_transaction_by_external_id) | **GET** /transactions/external_tx_id/{externalTxId} | Get a specific transaction by external transaction ID
*TransactionsApi* | [**get_transactions**](docs/TransactionsApi.md#get_transactions) | **GET** /transactions | Get transaction history
*TransactionsApi* | [**set_confirmation_threshold_by_transaction_hash**](docs/TransactionsApi.md#set_confirmation_threshold_by_transaction_hash) | **POST** /txHash/{txHash}/set_confirmation_threshold | Set confirmation threshold by transaction hash
*TransactionsApi* | [**set_transaction_confirmation_threshold**](docs/TransactionsApi.md#set_transaction_confirmation_threshold) | **POST** /transactions/{txId}/set_confirmation_threshold | Set confirmation threshold by Fireblocks Transaction ID
*TransactionsApi* | [**unfreeze_transaction**](docs/TransactionsApi.md#unfreeze_transaction) | **POST** /transactions/{txId}/unfreeze | Unfreeze a transaction
*TransactionsApi* | [**utxo_boost_transaction**](docs/TransactionsApi.md#utxo_boost_transaction) | **POST** /transactions/{txId}/utxo/boost | Boost a stuck UTXO transaction
*TransactionsApi* | [**validate_address**](docs/TransactionsApi.md#validate_address) | **GET** /transactions/validate_address/{assetId}/{address} | Validate destination address
*TransferOrchestratorApi* | [**cancel_bulk_transfer**](docs/TransferOrchestratorApi.md#cancel_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/cancel | Cancel a bulk transfer
*TransferOrchestratorApi* | [**create_bulk_transfer**](docs/TransferOrchestratorApi.md#create_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers | Create a bulk transfer
*TransferOrchestratorApi* | [**delete_bulk_transfer**](docs/TransferOrchestratorApi.md#delete_bulk_transfer) | **DELETE** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Delete a draft bulk transfer
*TransferOrchestratorApi* | [**delete_invalid_transfer_request**](docs/TransferOrchestratorApi.md#delete_invalid_transfer_request) | **DELETE** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Delete an invalid transfer request
*TransferOrchestratorApi* | [**delete_transfer_request**](docs/TransferOrchestratorApi.md#delete_transfer_request) | **DELETE** /transfer_orchestrator/transfer_requests/{transferRequestId} | Delete a transfer request from a draft bulk transfer
*TransferOrchestratorApi* | [**get_bulk_transfer**](docs/TransferOrchestratorApi.md#get_bulk_transfer) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Get a bulk transfer
*TransferOrchestratorApi* | [**get_bulk_transfer_assets**](docs/TransferOrchestratorApi.md#get_bulk_transfer_assets) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/assets | List the assets of a bulk transfer
*TransferOrchestratorApi* | [**get_bulk_transfer_batches**](docs/TransferOrchestratorApi.md#get_bulk_transfer_batches) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/batches | List the batches of a bulk transfer
*TransferOrchestratorApi* | [**get_bulk_transfer_requests**](docs/TransferOrchestratorApi.md#get_bulk_transfer_requests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/transfer_requests | List the transfer requests of a bulk transfer
*TransferOrchestratorApi* | [**get_bulk_transfers**](docs/TransferOrchestratorApi.md#get_bulk_transfers) | **GET** /transfer_orchestrator/bulk_transfers | List bulk transfers
*TransferOrchestratorApi* | [**get_invalid_bulk_transfer_requests**](docs/TransferOrchestratorApi.md#get_invalid_bulk_transfer_requests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/invalid_transfer_requests | List invalid transfer requests of a bulk transfer
*TransferOrchestratorApi* | [**submit_bulk_transfer**](docs/TransferOrchestratorApi.md#submit_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/submit | Submit a bulk transfer
*TransferOrchestratorApi* | [**update_bulk_transfer**](docs/TransferOrchestratorApi.md#update_bulk_transfer) | **PATCH** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Change the source of a draft bulk transfer
*TransferOrchestratorApi* | [**update_invalid_transfer_request**](docs/TransferOrchestratorApi.md#update_invalid_transfer_request) | **PATCH** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Fix an invalid transfer request
*TransferOrchestratorApi* | [**update_transfer_request**](docs/TransferOrchestratorApi.md#update_transfer_request) | **PATCH** /transfer_orchestrator/transfer_requests/{transferRequestId} | Update a transfer request
*TransferOrchestratorApi* | [**validate_bulk_transfer**](docs/TransferOrchestratorApi.md#validate_bulk_transfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/validate | Validate a bulk transfer
*TravelRuleApi* | [**create_trust_proof_of_address**](docs/TravelRuleApi.md#create_trust_proof_of_address) | **POST** /screening/travel_rule/providers/trust/proof_of_address | Create Trust Network Proof of Address
*TravelRuleApi* | [**get_trust_proof_of_address**](docs/TravelRuleApi.md#get_trust_proof_of_address) | **GET** /screening/travel_rule/providers/trust/proof_of_address/{transactionId} | Retrieve Trust Network Proof of Address Signature
*TravelRuleApi* | [**get_vasp_for_vault**](docs/TravelRuleApi.md#get_vasp_for_vault) | **GET** /screening/travel_rule/vault/{vaultAccountId}/vasp | Get assigned VASP to vault
*TravelRuleApi* | [**get_vaspby_did**](docs/TravelRuleApi.md#get_vaspby_did) | **GET** /screening/travel_rule/vasp/{did} | Get VASP details
*TravelRuleApi* | [**get_vasps**](docs/TravelRuleApi.md#get_vasps) | **GET** /screening/travel_rule/vasp | Get All VASPs
*TravelRuleApi* | [**set_vasp_for_vault**](docs/TravelRuleApi.md#set_vasp_for_vault) | **POST** /screening/travel_rule/vault/{vaultAccountId}/vasp | Assign VASP to vault
*TravelRuleApi* | [**update_vasp**](docs/TravelRuleApi.md#update_vasp) | **PUT** /screening/travel_rule/vasp/update | Add jsonDidKey to VASP details
*TravelRuleApi* | [**validate_full_travel_rule_transaction**](docs/TravelRuleApi.md#validate_full_travel_rule_transaction) | **POST** /screening/travel_rule/transaction/validate/full | Validate Full Travel Rule Transaction
*TravelRuleApi* | [**validate_travel_rule_transaction**](docs/TravelRuleApi.md#validate_travel_rule_transaction) | **POST** /screening/travel_rule/transaction/validate | Validate Travel Rule Transaction
*UTXOManagementApi* | [**get_utxo_selection_config**](docs/UTXOManagementApi.md#get_utxo_selection_config) | **GET** /utxo_management/selection_config | Get UTXO selection config
*UTXOManagementApi* | [**get_utxos**](docs/UTXOManagementApi.md#get_utxos) | **GET** /utxo_management/{vaultAccountId}/{assetId}/unspent_outputs | List unspent outputs (UTXOs)
*UTXOManagementApi* | [**get_vault_asset_utxo_selection_config**](docs/UTXOManagementApi.md#get_vault_asset_utxo_selection_config) | **GET** /utxo_management/{vaultAccountId}/{assetId}/selection_config | Get vault and asset UTXO selection config
*UTXOManagementApi* | [**update_utxo_labels**](docs/UTXOManagementApi.md#update_utxo_labels) | **PATCH** /utxo_management/{vaultAccountId}/{assetId}/labels | Attach or detach labels to/from UTXOs
*UTXOManagementApi* | [**upsert_utxo_selection_config**](docs/UTXOManagementApi.md#upsert_utxo_selection_config) | **PUT** /utxo_management/selection_config | Upsert UTXO selection config
*UTXOManagementApi* | [**upsert_vault_asset_utxo_selection_config**](docs/UTXOManagementApi.md#upsert_vault_asset_utxo_selection_config) | **PUT** /utxo_management/{vaultAccountId}/{assetId}/selection_config | Upsert vault and asset UTXO selection config
*UserGroupsApi* | [**create_user_group**](docs/UserGroupsApi.md#create_user_group) | **POST** /management/user_groups | Create user group
*UserGroupsApi* | [**delete_user_group**](docs/UserGroupsApi.md#delete_user_group) | **DELETE** /management/user_groups/{groupId} | Delete user group
*UserGroupsApi* | [**get_user_group**](docs/UserGroupsApi.md#get_user_group) | **GET** /management/user_groups/{groupId} | Get user group
*UserGroupsApi* | [**get_user_groups**](docs/UserGroupsApi.md#get_user_groups) | **GET** /management/user_groups | List user groups
*UserGroupsApi* | [**update_user_group**](docs/UserGroupsApi.md#update_user_group) | **PUT** /management/user_groups/{groupId} | Update user group
*UsersApi* | [**get_users**](docs/UsersApi.md#get_users) | **GET** /users | List users
*VaultsApi* | [**activate_asset_for_vault_account**](docs/VaultsApi.md#activate_asset_for_vault_account) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/activate | Activate a wallet in a vault account
*VaultsApi* | [**activate_usdc_gateway_wallet**](docs/VaultsApi.md#activate_usdc_gateway_wallet) | **POST** /vault/accounts/{vaultAccountId}/usdc_gateway/activate | Activate a USDC Gateway wallet
*VaultsApi* | [**attach_or_detach_tags_from_vault_accounts**](docs/VaultsApi.md#attach_or_detach_tags_from_vault_accounts) | **POST** /vault/accounts/attached_tags | Attach or detach tags from vault accounts
*VaultsApi* | [**create_legacy_address**](docs/VaultsApi.md#create_legacy_address) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/create_legacy | Convert a segwit address to legacy format
*VaultsApi* | [**create_multiple_accounts**](docs/VaultsApi.md#create_multiple_accounts) | **POST** /vault/accounts/bulk | Bulk creation of new vault accounts
*VaultsApi* | [**create_multiple_deposit_addresses**](docs/VaultsApi.md#create_multiple_deposit_addresses) | **POST** /vault/accounts/addresses/bulk | Bulk creation of new deposit addresses
*VaultsApi* | [**create_omnibus_addresses**](docs/VaultsApi.md#create_omnibus_addresses) | **POST** /vault/accounts/{vaultAccountId}/omnibus/{protocol}/{assetId}/addresses/bulk | Create omnibus deposit addresses
*VaultsApi* | [**create_vault_account**](docs/VaultsApi.md#create_vault_account) | **POST** /vault/accounts | Create a new vault account
*VaultsApi* | [**create_vault_account_asset**](docs/VaultsApi.md#create_vault_account_asset) | **POST** /vault/accounts/{vaultAccountId}/{assetId} | Create a new vault wallet
*VaultsApi* | [**create_vault_account_asset_address**](docs/VaultsApi.md#create_vault_account_asset_address) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/addresses | Create new asset deposit address
*VaultsApi* | [**deactivate_usdc_gateway_wallet**](docs/VaultsApi.md#deactivate_usdc_gateway_wallet) | **POST** /vault/accounts/{vaultAccountId}/usdc_gateway/deactivate | Deactivate a USDC Gateway wallet
*VaultsApi* | [**disable_usdc_gateway_deposit_automation_schedule**](docs/VaultsApi.md#disable_usdc_gateway_deposit_automation_schedule) | **DELETE** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation/{automationId} | Stop a USDC Gateway deposit automation&#39;s schedule
*VaultsApi* | [**get_asset_wallets**](docs/VaultsApi.md#get_asset_wallets) | **GET** /vault/asset_wallets | Get vault wallets (Paginated)
*VaultsApi* | [**get_create_multiple_deposit_addresses_job_status**](docs/VaultsApi.md#get_create_multiple_deposit_addresses_job_status) | **GET** /vault/accounts/addresses/bulk/{jobId} | Get the job status of the bulk deposit address creation
*VaultsApi* | [**get_create_multiple_vault_accounts_job_status**](docs/VaultsApi.md#get_create_multiple_vault_accounts_job_status) | **GET** /vault/accounts/bulk/{jobId} | Get job status of bulk creation of new vault accounts
*VaultsApi* | [**get_max_bip_index_used**](docs/VaultsApi.md#get_max_bip_index_used) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/max_bip44_index_used | Get maximum BIP44 index used
*VaultsApi* | [**get_max_spendable_amount**](docs/VaultsApi.md#get_max_spendable_amount) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/max_spendable_amount | Get max spendable amount in a transaction
*VaultsApi* | [**get_omnibus_addresses**](docs/VaultsApi.md#get_omnibus_addresses) | **GET** /vault/accounts/{vaultAccountId}/omnibus/{protocol}/{assetId}/addresses | List omnibus deposit addresses
*VaultsApi* | [**get_omnibus_balances**](docs/VaultsApi.md#get_omnibus_balances) | **GET** /vault/accounts/{vaultAccountId}/omnibus/EVM/{assetId}/balances | List omnibus deposit address balances
*VaultsApi* | [**get_paged_vault_accounts**](docs/VaultsApi.md#get_paged_vault_accounts) | **GET** /vault/accounts_paged | Get vault accounts (Paginated)
*VaultsApi* | [**get_public_key_info**](docs/VaultsApi.md#get_public_key_info) | **GET** /vault/public_key_info | Get the public key for a derivation path
*VaultsApi* | [**get_public_key_info_for_address**](docs/VaultsApi.md#get_public_key_info_for_address) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/{change}/{addressIndex}/public_key_info | Get an asset&#39;s public key
*VaultsApi* | [**get_unspent_inputs**](docs/VaultsApi.md#get_unspent_inputs) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/unspent_inputs | Get UTXO unspent inputs information
*VaultsApi* | [**get_usdc_gateway_deposit_automation**](docs/VaultsApi.md#get_usdc_gateway_deposit_automation) | **GET** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation | Read the USDC Gateway deposit automations for a vault account
*VaultsApi* | [**get_usdc_gateway_wallet_info**](docs/VaultsApi.md#get_usdc_gateway_wallet_info) | **GET** /vault/accounts/{vaultAccountId}/usdc_gateway | Get USDC Gateway wallet info
*VaultsApi* | [**get_vault_account**](docs/VaultsApi.md#get_vault_account) | **GET** /vault/accounts/{vaultAccountId} | Get a vault account by ID
*VaultsApi* | [**get_vault_account_asset**](docs/VaultsApi.md#get_vault_account_asset) | **GET** /vault/accounts/{vaultAccountId}/{assetId} | Get the asset balance for a vault account
*VaultsApi* | [**get_vault_account_asset_addresses**](docs/VaultsApi.md#get_vault_account_asset_addresses) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/addresses | Get asset addresses
*VaultsApi* | [**get_vault_account_asset_addresses_paginated**](docs/VaultsApi.md#get_vault_account_asset_addresses_paginated) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/addresses_paginated | Get addresses (Paginated)
*VaultsApi* | [**get_vault_accounts**](docs/VaultsApi.md#get_vault_accounts) | **GET** /vault/accounts | Get vault accounts
*VaultsApi* | [**get_vault_assets**](docs/VaultsApi.md#get_vault_assets) | **GET** /vault/assets | Get asset balance for chosen assets
*VaultsApi* | [**get_vault_balance_by_asset**](docs/VaultsApi.md#get_vault_balance_by_asset) | **GET** /vault/assets/{assetId} | Get vault balance by an asset
*VaultsApi* | [**hide_vault_account**](docs/VaultsApi.md#hide_vault_account) | **POST** /vault/accounts/{vaultAccountId}/hide | Hide a vault account in the console
*VaultsApi* | [**lookup_vault_by_address**](docs/VaultsApi.md#lookup_vault_by_address) | **GET** /vault/lookup_by_address | Look up a vault account by blockchain address
*VaultsApi* | [**register_tempo_omnibus_wallet**](docs/VaultsApi.md#register_tempo_omnibus_wallet) | **POST** /vault/accounts/{vaultAccountId}/omnibus/TEMPO/{assetId}/register | Register a Tempo omnibus wallet
*VaultsApi* | [**set_customer_ref_id_for_address**](docs/VaultsApi.md#set_customer_ref_id_for_address) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/set_customer_ref_id | Assign AML customer reference ID
*VaultsApi* | [**set_usdc_gateway_deposit_automation**](docs/VaultsApi.md#set_usdc_gateway_deposit_automation) | **POST** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation | Set up a USDC Gateway deposit automation for a vault account
*VaultsApi* | [**set_vault_account_auto_fuel**](docs/VaultsApi.md#set_vault_account_auto_fuel) | **POST** /vault/accounts/{vaultAccountId}/set_auto_fuel | Set auto fueling to on or off
*VaultsApi* | [**set_vault_account_customer_ref_id**](docs/VaultsApi.md#set_vault_account_customer_ref_id) | **POST** /vault/accounts/{vaultAccountId}/set_customer_ref_id | Set an AML/KYT ID for a vault account
*VaultsApi* | [**trigger_omnibus_sweep**](docs/VaultsApi.md#trigger_omnibus_sweep) | **POST** /vault/accounts/{vaultAccountId}/omnibus/EVM/{assetId}/sweep | Sweep omnibus deposit addresses
*VaultsApi* | [**unhide_vault_account**](docs/VaultsApi.md#unhide_vault_account) | **POST** /vault/accounts/{vaultAccountId}/unhide | Unhide a vault account in the console
*VaultsApi* | [**update_omnibus_address_description**](docs/VaultsApi.md#update_omnibus_address_description) | **PATCH** /vault/accounts/{vaultAccountId}/omnibus/{protocol}/{assetId}/addresses/{addressIndex} | Update an omnibus deposit address description
*VaultsApi* | [**update_usdc_gateway_deposit_automation**](docs/VaultsApi.md#update_usdc_gateway_deposit_automation) | **PATCH** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation/{automationId} | Change a USDC Gateway deposit automation
*VaultsApi* | [**update_vault_account**](docs/VaultsApi.md#update_vault_account) | **PUT** /vault/accounts/{vaultAccountId} | Rename a vault account
*VaultsApi* | [**update_vault_account_asset_address**](docs/VaultsApi.md#update_vault_account_asset_address) | **PUT** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId} | Update address description
*VaultsApi* | [**update_vault_account_asset_balance**](docs/VaultsApi.md#update_vault_account_asset_balance) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/balance | Refresh asset balance data
*Web3ConnectionsApi* | [**create**](docs/Web3ConnectionsApi.md#create) | **POST** /connections/wc | Create a new Web3 connection.
*Web3ConnectionsApi* | [**get**](docs/Web3ConnectionsApi.md#get) | **GET** /connections | List all open Web3 connections.
*Web3ConnectionsApi* | [**remove**](docs/Web3ConnectionsApi.md#remove) | **DELETE** /connections/wc/{id} | Remove an existing Web3 connection.
*Web3ConnectionsApi* | [**submit**](docs/Web3ConnectionsApi.md#submit) | **PUT** /connections/wc/{id} | Respond to a pending Web3 connection request.
*WebhooksApi* | [**resend_transaction_webhooks**](docs/WebhooksApi.md#resend_transaction_webhooks) | **POST** /webhooks/resend/{txId} | Resend webhooks for a transaction by ID
*WebhooksApi* | [**resend_webhooks**](docs/WebhooksApi.md#resend_webhooks) | **POST** /webhooks/resend | Resend failed webhooks
*WebhooksV2Api* | [**create_webhook**](docs/WebhooksV2Api.md#create_webhook) | **POST** /webhooks | Create a new webhook
*WebhooksV2Api* | [**create_webhook_custom_headers**](docs/WebhooksV2Api.md#create_webhook_custom_headers) | **POST** /webhooks_settings/custom_headers | Create a custom headers set
*WebhooksV2Api* | [**create_webhook_mtls_config**](docs/WebhooksV2Api.md#create_webhook_mtls_config) | **POST** /webhooks_settings/mtls | Create an mTLS configuration
*WebhooksV2Api* | [**create_webhook_oauth**](docs/WebhooksV2Api.md#create_webhook_oauth) | **POST** /webhooks_settings/oauth | Create OAuth credentials
*WebhooksV2Api* | [**delete_webhook**](docs/WebhooksV2Api.md#delete_webhook) | **DELETE** /webhooks/{webhookId} | Delete webhook
*WebhooksV2Api* | [**delete_webhook_custom_headers**](docs/WebhooksV2Api.md#delete_webhook_custom_headers) | **DELETE** /webhooks_settings/custom_headers/{webhookCustomHeadersId} | Delete a custom headers set
*WebhooksV2Api* | [**delete_webhook_mtls_config**](docs/WebhooksV2Api.md#delete_webhook_mtls_config) | **DELETE** /webhooks_settings/mtls/{webhookMtlsId} | Delete an mTLS configuration
*WebhooksV2Api* | [**delete_webhook_oauth**](docs/WebhooksV2Api.md#delete_webhook_oauth) | **DELETE** /webhooks_settings/oauth/{webhookOauthId} | Delete OAuth credentials
*WebhooksV2Api* | [**get_metrics**](docs/WebhooksV2Api.md#get_metrics) | **GET** /webhooks/{webhookId}/metrics/{metricName} | Get webhook metrics
*WebhooksV2Api* | [**get_mtls_csr**](docs/WebhooksV2Api.md#get_mtls_csr) | **GET** /webhooks_settings/mtls_csr | Get mTLS CSR
*WebhooksV2Api* | [**get_notification**](docs/WebhooksV2Api.md#get_notification) | **GET** /webhooks/{webhookId}/notifications/{notificationId} | Get notification by id
*WebhooksV2Api* | [**get_notification_attempts**](docs/WebhooksV2Api.md#get_notification_attempts) | **GET** /webhooks/{webhookId}/notifications/{notificationId}/attempts | Get notification attempts
*WebhooksV2Api* | [**get_notifications**](docs/WebhooksV2Api.md#get_notifications) | **GET** /webhooks/{webhookId}/notifications | Get all notifications by webhook id
*WebhooksV2Api* | [**get_resend_by_query_job_status**](docs/WebhooksV2Api.md#get_resend_by_query_job_status) | **GET** /webhooks/{webhookId}/notifications/resend_by_query/jobs/{jobId} | Get resend by query job status
*WebhooksV2Api* | [**get_resend_job_status**](docs/WebhooksV2Api.md#get_resend_job_status) | **GET** /webhooks/{webhookId}/notifications/resend_failed/jobs/{jobId} | Get resend job status
*WebhooksV2Api* | [**get_webhook**](docs/WebhooksV2Api.md#get_webhook) | **GET** /webhooks/{webhookId} | Get webhook by id
*WebhooksV2Api* | [**get_webhook_custom_headers**](docs/WebhooksV2Api.md#get_webhook_custom_headers) | **GET** /webhooks_settings/custom_headers/{webhookCustomHeadersId} | Get a custom headers set by id
*WebhooksV2Api* | [**get_webhook_custom_headers_list**](docs/WebhooksV2Api.md#get_webhook_custom_headers_list) | **GET** /webhooks_settings/custom_headers | Get all custom headers sets
*WebhooksV2Api* | [**get_webhook_mtls_config**](docs/WebhooksV2Api.md#get_webhook_mtls_config) | **GET** /webhooks_settings/mtls/{webhookMtlsId} | Get an mTLS configuration by id
*WebhooksV2Api* | [**get_webhook_mtls_configs**](docs/WebhooksV2Api.md#get_webhook_mtls_configs) | **GET** /webhooks_settings/mtls | List the uploaded mTLS configurations
*WebhooksV2Api* | [**get_webhook_oauth**](docs/WebhooksV2Api.md#get_webhook_oauth) | **GET** /webhooks_settings/oauth/{webhookOauthId} | Get OAuth credentials by id
*WebhooksV2Api* | [**get_webhook_oauths**](docs/WebhooksV2Api.md#get_webhook_oauths) | **GET** /webhooks_settings/oauth | Get all OAuth credentials
*WebhooksV2Api* | [**get_webhooks**](docs/WebhooksV2Api.md#get_webhooks) | **GET** /webhooks | Get all webhooks
*WebhooksV2Api* | [**resend_failed_notifications**](docs/WebhooksV2Api.md#resend_failed_notifications) | **POST** /webhooks/{webhookId}/notifications/resend_failed | Resend failed notifications
*WebhooksV2Api* | [**resend_notification_by_id**](docs/WebhooksV2Api.md#resend_notification_by_id) | **POST** /webhooks/{webhookId}/notifications/{notificationId}/resend | Resend notification by id
*WebhooksV2Api* | [**resend_notifications_by_query**](docs/WebhooksV2Api.md#resend_notifications_by_query) | **POST** /webhooks/{webhookId}/notifications/resend_by_query | Resend notifications by query
*WebhooksV2Api* | [**resend_notifications_by_resource_id**](docs/WebhooksV2Api.md#resend_notifications_by_resource_id) | **POST** /webhooks/{webhookId}/notifications/resend_by_resource | Resend notifications by resource Id
*WebhooksV2Api* | [**revoke_webhook_oauth_key**](docs/WebhooksV2Api.md#revoke_webhook_oauth_key) | **POST** /webhooks_settings/oauth/{webhookOauthId}/revoke_key | Revoke a signing key of OAuth credentials
*WebhooksV2Api* | [**rotate_webhook_oauth_key**](docs/WebhooksV2Api.md#rotate_webhook_oauth_key) | **POST** /webhooks_settings/oauth/{webhookOauthId}/rotate_key | Rotate the signing key of OAuth credentials
*WebhooksV2Api* | [**update_webhook**](docs/WebhooksV2Api.md#update_webhook) | **PATCH** /webhooks/{webhookId} | Update webhook
*WebhooksV2Api* | [**update_webhook_custom_headers**](docs/WebhooksV2Api.md#update_webhook_custom_headers) | **PATCH** /webhooks_settings/custom_headers/{webhookCustomHeadersId} | Update a custom headers set
*WebhooksV2Api* | [**update_webhook_mtls_config**](docs/WebhooksV2Api.md#update_webhook_mtls_config) | **PATCH** /webhooks_settings/mtls/{webhookMtlsId} | Update an mTLS configuration
*WebhooksV2Api* | [**update_webhook_oauth**](docs/WebhooksV2Api.md#update_webhook_oauth) | **PATCH** /webhooks_settings/oauth/{webhookOauthId} | Update OAuth credentials
*WorkspaceApi* | [**freeze_workspace**](docs/WorkspaceApi.md#freeze_workspace) | **POST** /workspace/freeze | Freeze
*WorkspaceApi* | [**get_workspace**](docs/WorkspaceApi.md#get_workspace) | **GET** /workspace | Get workspace
*WorkspaceStatusApi* | [**get_workspace_status**](docs/WorkspaceStatusApi.md#get_workspace_status) | **GET** /management/workspace_status | Returns current workspace status
*WhitelistIpAddressesApi* | [**get_whitelist_ip_addresses**](docs/WhitelistIpAddressesApi.md#get_whitelist_ip_addresses) | **GET** /management/api_users/{userId}/whitelist_ip_addresses | Get whitelisted ip addresses for an API Key


## Documentation For Models

 - [APIUser](docs/APIUser.md)
 - [AbaPaymentInfo](docs/AbaPaymentInfo.md)
 - [AbiFunction](docs/AbiFunction.md)
 - [AcceptFindingRequest](docs/AcceptFindingRequest.md)
 - [AccessRegistryAddressItem](docs/AccessRegistryAddressItem.md)
 - [AccessRegistryCurrentStateResponse](docs/AccessRegistryCurrentStateResponse.md)
 - [AccessRegistryCurrentStateResponse2](docs/AccessRegistryCurrentStateResponse2.md)
 - [AccessRegistrySummaryResponse](docs/AccessRegistrySummaryResponse.md)
 - [AccessType](docs/AccessType.md)
 - [AccessTypeResponse](docs/AccessTypeResponse.md)
 - [Account](docs/Account.md)
 - [AccountAccess](docs/AccountAccess.md)
 - [AccountAccessResponse](docs/AccountAccessResponse.md)
 - [AccountBase](docs/AccountBase.md)
 - [AccountBasedAccessProvider](docs/AccountBasedAccessProvider.md)
 - [AccountBasedAccessProviderInfo](docs/AccountBasedAccessProviderInfo.md)
 - [AccountConfig](docs/AccountConfig.md)
 - [AccountHolderDetails](docs/AccountHolderDetails.md)
 - [AccountIdentifier](docs/AccountIdentifier.md)
 - [AccountReference](docs/AccountReference.md)
 - [AccountType](docs/AccountType.md)
 - [AccountType2](docs/AccountType2.md)
 - [AchAccountType](docs/AchAccountType.md)
 - [AchAddress](docs/AchAddress.md)
 - [AchDestination](docs/AchDestination.md)
 - [AchPaymentInfo](docs/AchPaymentInfo.md)
 - [ActionRecord](docs/ActionRecord.md)
 - [ActivateBlockchainResponse](docs/ActivateBlockchainResponse.md)
 - [ActiveContractCreatedEvent](docs/ActiveContractCreatedEvent.md)
 - [ActiveContractEntry](docs/ActiveContractEntry.md)
 - [ActiveContractEntryBody](docs/ActiveContractEntryBody.md)
 - [ActiveContractsCumulativeFilter](docs/ActiveContractsCumulativeFilter.md)
 - [ActiveContractsCumulativeFilterIdentifierFilter](docs/ActiveContractsCumulativeFilterIdentifierFilter.md)
 - [ActiveContractsEventFormat](docs/ActiveContractsEventFormat.md)
 - [ActiveContractsInterfaceFilter](docs/ActiveContractsInterfaceFilter.md)
 - [ActiveContractsInterfaceFilterBody](docs/ActiveContractsInterfaceFilterBody.md)
 - [ActiveContractsInterfaceFilterValue](docs/ActiveContractsInterfaceFilterValue.md)
 - [ActiveContractsPartyFilter](docs/ActiveContractsPartyFilter.md)
 - [ActiveContractsRequest](docs/ActiveContractsRequest.md)
 - [ActiveContractsRequestPayload](docs/ActiveContractsRequestPayload.md)
 - [ActiveContractsResponse](docs/ActiveContractsResponse.md)
 - [ActiveContractsTemplateFilter](docs/ActiveContractsTemplateFilter.md)
 - [ActiveContractsTemplateFilterBody](docs/ActiveContractsTemplateFilterBody.md)
 - [ActiveContractsTemplateFilterValue](docs/ActiveContractsTemplateFilterValue.md)
 - [ActiveContractsWildcardFilter](docs/ActiveContractsWildcardFilter.md)
 - [ActiveContractsWildcardFilterBody](docs/ActiveContractsWildcardFilterBody.md)
 - [ActiveContractsWildcardFilterValue](docs/ActiveContractsWildcardFilterValue.md)
 - [ActiveRolesResponse](docs/ActiveRolesResponse.md)
 - [AdapterProcessingResult](docs/AdapterProcessingResult.md)
 - [AddAbiRequestDto](docs/AddAbiRequestDto.md)
 - [AddAssetToExternalWalletRequest](docs/AddAssetToExternalWalletRequest.md)
 - [AddCollateralRequestBody](docs/AddCollateralRequestBody.md)
 - [AddConnectedAccountRequest](docs/AddConnectedAccountRequest.md)
 - [AddConnectedAccountResponse](docs/AddConnectedAccountResponse.md)
 - [AddContractAssetRequest](docs/AddContractAssetRequest.md)
 - [AddCosignerRequest](docs/AddCosignerRequest.md)
 - [AddCosignerResponse](docs/AddCosignerResponse.md)
 - [AddExchangeAccountRequest](docs/AddExchangeAccountRequest.md)
 - [AddExchangeAccountResponse](docs/AddExchangeAccountResponse.md)
 - [AddedConnectedAccountItem](docs/AddedConnectedAccountItem.md)
 - [AdditionalInfo](docs/AdditionalInfo.md)
 - [AdditionalInfoRequest](docs/AdditionalInfoRequest.md)
 - [AdditionalInfoRequestAdditionalInfo](docs/AdditionalInfoRequestAdditionalInfo.md)
 - [AddressBalanceItemDto](docs/AddressBalanceItemDto.md)
 - [AddressBalancePagedResponse](docs/AddressBalancePagedResponse.md)
 - [AddressBalancePagedResponse2](docs/AddressBalancePagedResponse2.md)
 - [AddressNotAvailableError](docs/AddressNotAvailableError.md)
 - [AddressRegistryAddVaultOptOutsRequest](docs/AddressRegistryAddVaultOptOutsRequest.md)
 - [AddressRegistryAddVaultOptOutsRequestVaultAccountIdsInner](docs/AddressRegistryAddVaultOptOutsRequestVaultAccountIdsInner.md)
 - [AddressRegistryAddVaultOptOutsResponse](docs/AddressRegistryAddVaultOptOutsResponse.md)
 - [AddressRegistryCreateProofOfOwnershipRequest](docs/AddressRegistryCreateProofOfOwnershipRequest.md)
 - [AddressRegistryCreateProofOfOwnershipResponse](docs/AddressRegistryCreateProofOfOwnershipResponse.md)
 - [AddressRegistryCustomerRegistryResponse](docs/AddressRegistryCustomerRegistryResponse.md)
 - [AddressRegistryGetVaultOptOutResponse](docs/AddressRegistryGetVaultOptOutResponse.md)
 - [AddressRegistryLegalEntity](docs/AddressRegistryLegalEntity.md)
 - [AddressRegistryListVaultOptOutsResponse](docs/AddressRegistryListVaultOptOutsResponse.md)
 - [AddressRegistryRemoveAllVaultOptOutsResponse](docs/AddressRegistryRemoveAllVaultOptOutsResponse.md)
 - [AddressRegistryRemoveVaultOptOutResponse](docs/AddressRegistryRemoveVaultOptOutResponse.md)
 - [AddressRegistryTenantRegistryResponse](docs/AddressRegistryTenantRegistryResponse.md)
 - [AddressRegistryVaultListOrder](docs/AddressRegistryVaultListOrder.md)
 - [AddressRegistryVaultOptOutItem](docs/AddressRegistryVaultOptOutItem.md)
 - [AddressRegistryVerifyProofOfOwnershipRequest](docs/AddressRegistryVerifyProofOfOwnershipRequest.md)
 - [AddressRegistryVerifyProofOfOwnershipResponse](docs/AddressRegistryVerifyProofOfOwnershipResponse.md)
 - [AddressReverseLookupResponse](docs/AddressReverseLookupResponse.md)
 - [AddressesFilters](docs/AddressesFilters.md)
 - [AlertExposureTypeEnum](docs/AlertExposureTypeEnum.md)
 - [AlertLevelEnum](docs/AlertLevelEnum.md)
 - [AllowListPayload](docs/AllowListPayload.md)
 - [AllowlistEntry](docs/AllowlistEntry.md)
 - [AllowlistEntryResponse](docs/AllowlistEntryResponse.md)
 - [AllowlistEntryStatus](docs/AllowlistEntryStatus.md)
 - [AllowlistMetadata](docs/AllowlistMetadata.md)
 - [AllowlistResponse](docs/AllowlistResponse.md)
 - [AmlAlert](docs/AmlAlert.md)
 - [AmlBypassReasonEnum](docs/AmlBypassReasonEnum.md)
 - [AmlMatchedRule](docs/AmlMatchedRule.md)
 - [AmlRegistrationResult](docs/AmlRegistrationResult.md)
 - [AmlRegistrationResultFullPayload](docs/AmlRegistrationResultFullPayload.md)
 - [AmlResult](docs/AmlResult.md)
 - [AmlScreeningResult](docs/AmlScreeningResult.md)
 - [AmlStatusEnum](docs/AmlStatusEnum.md)
 - [AmlVerdictManualRequest](docs/AmlVerdictManualRequest.md)
 - [AmlVerdictManualResponse](docs/AmlVerdictManualResponse.md)
 - [AmountAndChainDescriptor](docs/AmountAndChainDescriptor.md)
 - [AmountConfig](docs/AmountConfig.md)
 - [AmountConfigCurrency](docs/AmountConfigCurrency.md)
 - [AmountInfo](docs/AmountInfo.md)
 - [AmountOverTimeConfig](docs/AmountOverTimeConfig.md)
 - [AmountRange](docs/AmountRange.md)
 - [AmountRangeMinMax](docs/AmountRangeMinMax.md)
 - [AmountRangeMinMax2](docs/AmountRangeMinMax2.md)
 - [ApiUsersPaginatedResponse](docs/ApiUsersPaginatedResponse.md)
 - [ApprovalApiKey](docs/ApprovalApiKey.md)
 - [ApprovalApiPublicKey](docs/ApprovalApiPublicKey.md)
 - [ApprovalRequest](docs/ApprovalRequest.md)
 - [ApprovalRequestItem](docs/ApprovalRequestItem.md)
 - [ApproveApprovalRequest](docs/ApproveApprovalRequest.md)
 - [ApproversConfig](docs/ApproversConfig.md)
 - [ApproversConfigApprovalGroupsInner](docs/ApproversConfigApprovalGroupsInner.md)
 - [Apy](docs/Apy.md)
 - [ArsConfigResponse](docs/ArsConfigResponse.md)
 - [Asset](docs/Asset.md)
 - [AssetAlreadyExistHttpError](docs/AssetAlreadyExistHttpError.md)
 - [AssetAmount](docs/AssetAmount.md)
 - [AssetBadRequestErrorResponse](docs/AssetBadRequestErrorResponse.md)
 - [AssetClass](docs/AssetClass.md)
 - [AssetConfig](docs/AssetConfig.md)
 - [AssetConflictErrorResponse](docs/AssetConflictErrorResponse.md)
 - [AssetDetailsMetadata](docs/AssetDetailsMetadata.md)
 - [AssetDetailsOnchain](docs/AssetDetailsOnchain.md)
 - [AssetFeature](docs/AssetFeature.md)
 - [AssetForbiddenErrorResponse](docs/AssetForbiddenErrorResponse.md)
 - [AssetInternalServerErrorResponse](docs/AssetInternalServerErrorResponse.md)
 - [AssetMedia](docs/AssetMedia.md)
 - [AssetMediaAttributes](docs/AssetMediaAttributes.md)
 - [AssetMetadata](docs/AssetMetadata.md)
 - [AssetMetadataDto](docs/AssetMetadataDto.md)
 - [AssetMetadataRequest](docs/AssetMetadataRequest.md)
 - [AssetNotFoundErrorResponse](docs/AssetNotFoundErrorResponse.md)
 - [AssetNote](docs/AssetNote.md)
 - [AssetNoteRequest](docs/AssetNoteRequest.md)
 - [AssetOnchain](docs/AssetOnchain.md)
 - [AssetPriceForbiddenErrorResponse](docs/AssetPriceForbiddenErrorResponse.md)
 - [AssetPriceNotFoundErrorResponse](docs/AssetPriceNotFoundErrorResponse.md)
 - [AssetPriceResponse](docs/AssetPriceResponse.md)
 - [AssetResponse](docs/AssetResponse.md)
 - [AssetScope](docs/AssetScope.md)
 - [AssetTypeResponse](docs/AssetTypeResponse.md)
 - [AssetWallet](docs/AssetWallet.md)
 - [AssignVaultsToLegalEntityRequest](docs/AssignVaultsToLegalEntityRequest.md)
 - [AssignVaultsToLegalEntityResponse](docs/AssignVaultsToLegalEntityResponse.md)
 - [AttachDetachUtxoLabelsRequest](docs/AttachDetachUtxoLabelsRequest.md)
 - [AttachDetachUtxoLabelsResponse](docs/AttachDetachUtxoLabelsResponse.md)
 - [AuditEventTypeEnum](docs/AuditEventTypeEnum.md)
 - [AuditLogData](docs/AuditLogData.md)
 - [AuditLogEntry](docs/AuditLogEntry.md)
 - [AuditorData](docs/AuditorData.md)
 - [AuthorizationGroups](docs/AuthorizationGroups.md)
 - [AuthorizationInfo](docs/AuthorizationInfo.md)
 - [AutoApproveProtectedTagsOnVaultCreation](docs/AutoApproveProtectedTagsOnVaultCreation.md)
 - [AutomationSettingsRequest](docs/AutomationSettingsRequest.md)
 - [AutomationSettingsResponse](docs/AutomationSettingsResponse.md)
 - [BalanceHistoryItemDto](docs/BalanceHistoryItemDto.md)
 - [BalanceHistoryPagedResponse](docs/BalanceHistoryPagedResponse.md)
 - [BalanceHistoryPagedResponse2](docs/BalanceHistoryPagedResponse2.md)
 - [BankAddress](docs/BankAddress.md)
 - [BaseProvider](docs/BaseProvider.md)
 - [BasicAddressRequest](docs/BasicAddressRequest.md)
 - [BlockInfo](docs/BlockInfo.md)
 - [Blockchain](docs/Blockchain.md)
 - [BlockchainAddress](docs/BlockchainAddress.md)
 - [BlockchainDeclaredProperties](docs/BlockchainDeclaredProperties.md)
 - [BlockchainDestination](docs/BlockchainDestination.md)
 - [BlockchainEnvironment](docs/BlockchainEnvironment.md)
 - [BlockchainExplorer](docs/BlockchainExplorer.md)
 - [BlockchainMedia](docs/BlockchainMedia.md)
 - [BlockchainMetadata](docs/BlockchainMetadata.md)
 - [BlockchainNotFoundErrorResponse](docs/BlockchainNotFoundErrorResponse.md)
 - [BlockchainOnchain](docs/BlockchainOnchain.md)
 - [BlockchainResponse](docs/BlockchainResponse.md)
 - [BlockchainRpcAuth](docs/BlockchainRpcAuth.md)
 - [BlockchainSortField](docs/BlockchainSortField.md)
 - [BlockchainStateFilter](docs/BlockchainStateFilter.md)
 - [BlockchainTransfer](docs/BlockchainTransfer.md)
 - [BpsFee](docs/BpsFee.md)
 - [BulkProofOfOwnership](docs/BulkProofOfOwnership.md)
 - [BulkSigningKey](docs/BulkSigningKey.md)
 - [BulkSigningKeyJob](docs/BulkSigningKeyJob.md)
 - [BulkTransfer](docs/BulkTransfer.md)
 - [BulkTransferAsset](docs/BulkTransferAsset.md)
 - [BulkTransferBase](docs/BulkTransferBase.md)
 - [BulkTransferBatch](docs/BulkTransferBatch.md)
 - [BulkTransferBatchesPagedResponse](docs/BulkTransferBatchesPagedResponse.md)
 - [BulkTransferDetails](docs/BulkTransferDetails.md)
 - [BulkTransferListItem](docs/BulkTransferListItem.md)
 - [BulkTransferListItemDetails](docs/BulkTransferListItemDetails.md)
 - [BulkTransferListSimulation](docs/BulkTransferListSimulation.md)
 - [BulkTransferListSimulationDetails](docs/BulkTransferListSimulationDetails.md)
 - [BulkTransferListStatus](docs/BulkTransferListStatus.md)
 - [BulkTransferListStatusFilter](docs/BulkTransferListStatusFilter.md)
 - [BulkTransferSimulation](docs/BulkTransferSimulation.md)
 - [BulkTransferSimulationBase](docs/BulkTransferSimulationBase.md)
 - [BulkTransferSimulationDetails](docs/BulkTransferSimulationDetails.md)
 - [BulkTransferValidationSummary](docs/BulkTransferValidationSummary.md)
 - [BulkTransfersPagedResponse](docs/BulkTransfersPagedResponse.md)
 - [BusinessEntityTypeEnum](docs/BusinessEntityTypeEnum.md)
 - [BusinessIdentification](docs/BusinessIdentification.md)
 - [ByorkConfigResponse](docs/ByorkConfigResponse.md)
 - [ByorkSetTimeoutsRequest](docs/ByorkSetTimeoutsRequest.md)
 - [ByorkSetVerdictEnum](docs/ByorkSetVerdictEnum.md)
 - [ByorkTimeoutRange](docs/ByorkTimeoutRange.md)
 - [ByorkVerdictEnum](docs/ByorkVerdictEnum.md)
 - [ByorkVerdictRequest](docs/ByorkVerdictRequest.md)
 - [ByorkVerdictResponse](docs/ByorkVerdictResponse.md)
 - [ByorkVerdictResponseStatusEnum](docs/ByorkVerdictResponseStatusEnum.md)
 - [BypassReasonEnum](docs/BypassReasonEnum.md)
 - [CallAccepted](docs/CallAccepted.md)
 - [CallbackHandler](docs/CallbackHandler.md)
 - [CallbackHandlerRequest](docs/CallbackHandlerRequest.md)
 - [CancelTransactionResponse](docs/CancelTransactionResponse.md)
 - [CantonCall](docs/CantonCall.md)
 - [CantonCallAllowListAdd](docs/CantonCallAllowListAdd.md)
 - [CantonCallAllowListRemove](docs/CantonCallAllowListRemove.md)
 - [CantonCallCreateCommand](docs/CantonCallCreateCommand.md)
 - [CantonCallCreateCommandItem](docs/CantonCallCreateCommandItem.md)
 - [CantonCallDetails](docs/CantonCallDetails.md)
 - [CantonCallEndInvestorInvite](docs/CantonCallEndInvestorInvite.md)
 - [CantonCallEndInvestorInviteCancel](docs/CantonCallEndInvestorInviteCancel.md)
 - [CantonCallEndInvestorOffboard](docs/CantonCallEndInvestorOffboard.md)
 - [CantonCallExerciseCommand](docs/CantonCallExerciseCommand.md)
 - [CantonCallExerciseCommandItem](docs/CantonCallExerciseCommandItem.md)
 - [CantonCallGeneric](docs/CantonCallGeneric.md)
 - [CantonCallGenericPayload](docs/CantonCallGenericPayload.md)
 - [CantonCallJsCommands](docs/CantonCallJsCommands.md)
 - [CantonCallJsCommandsCommandsInner](docs/CantonCallJsCommandsCommandsInner.md)
 - [CantonCallParticipantOnboarding](docs/CantonCallParticipantOnboarding.md)
 - [CantonDetails](docs/CantonDetails.md)
 - [CantonDomainEnum](docs/CantonDomainEnum.md)
 - [CantonGenericCallDetails](docs/CantonGenericCallDetails.md)
 - [CantonOfferResponseDetails](docs/CantonOfferResponseDetails.md)
 - [CantonSettlementDetails](docs/CantonSettlementDetails.md)
 - [CantonVendorEnum](docs/CantonVendorEnum.md)
 - [ChainDescriptor](docs/ChainDescriptor.md)
 - [ChainInfoResponse](docs/ChainInfoResponse.md)
 - [ChannelDvnConfigWithConfirmations](docs/ChannelDvnConfigWithConfirmations.md)
 - [ChapsAddress](docs/ChapsAddress.md)
 - [ChapsDestination](docs/ChapsDestination.md)
 - [ChapsPaymentInfo](docs/ChapsPaymentInfo.md)
 - [CipsAddress](docs/CipsAddress.md)
 - [CipsDestination](docs/CipsDestination.md)
 - [CipsPaymentInfo](docs/CipsPaymentInfo.md)
 - [ClaimRewardsRequest](docs/ClaimRewardsRequest.md)
 - [CollectionBurnRequestDto](docs/CollectionBurnRequestDto.md)
 - [CollectionBurnResponseDto](docs/CollectionBurnResponseDto.md)
 - [CollectionDeployRequestDto](docs/CollectionDeployRequestDto.md)
 - [CollectionLinkDto](docs/CollectionLinkDto.md)
 - [CollectionMetadataDto](docs/CollectionMetadataDto.md)
 - [CollectionMintRequestDto](docs/CollectionMintRequestDto.md)
 - [CollectionMintResponseDto](docs/CollectionMintResponseDto.md)
 - [CollectionOwnershipResponse](docs/CollectionOwnershipResponse.md)
 - [CollectionTokenMetadataAttributeDto](docs/CollectionTokenMetadataAttributeDto.md)
 - [CollectionTokenMetadataDto](docs/CollectionTokenMetadataDto.md)
 - [CollectionType](docs/CollectionType.md)
 - [ComplianceRequirement](docs/ComplianceRequirement.md)
 - [ComplianceResultFullPayload](docs/ComplianceResultFullPayload.md)
 - [ComplianceResultStatusesEnum](docs/ComplianceResultStatusesEnum.md)
 - [ComplianceResults](docs/ComplianceResults.md)
 - [ComplianceScreeningResult](docs/ComplianceScreeningResult.md)
 - [ComplianceScreeningResultFullPayload](docs/ComplianceScreeningResultFullPayload.md)
 - [ComplianceScreeningStatusEnum](docs/ComplianceScreeningStatusEnum.md)
 - [ConfigChangeRequestStatus](docs/ConfigChangeRequestStatus.md)
 - [ConfigConversionOperationSnapshot](docs/ConfigConversionOperationSnapshot.md)
 - [ConfigDisbursementOperationSnapshot](docs/ConfigDisbursementOperationSnapshot.md)
 - [ConfigOperation](docs/ConfigOperation.md)
 - [ConfigOperationSnapshot](docs/ConfigOperationSnapshot.md)
 - [ConfigOperationStatus](docs/ConfigOperationStatus.md)
 - [ConfigTransferOperationSnapshot](docs/ConfigTransferOperationSnapshot.md)
 - [ConnectedAccount](docs/ConnectedAccount.md)
 - [ConnectedAccountApprovalStatus](docs/ConnectedAccountApprovalStatus.md)
 - [ConnectedAccountAssetType](docs/ConnectedAccountAssetType.md)
 - [ConnectedAccountBalances](docs/ConnectedAccountBalances.md)
 - [ConnectedAccountBalancesResponse](docs/ConnectedAccountBalancesResponse.md)
 - [ConnectedAccountCapability](docs/ConnectedAccountCapability.md)
 - [ConnectedAccountCredit](docs/ConnectedAccountCredit.md)
 - [ConnectedAccountErrorResponse](docs/ConnectedAccountErrorResponse.md)
 - [ConnectedAccountManifest](docs/ConnectedAccountManifest.md)
 - [ConnectedAccountRateResponse](docs/ConnectedAccountRateResponse.md)
 - [ConnectedAccountTotalBalance](docs/ConnectedAccountTotalBalance.md)
 - [ConnectedAccountTradingPair](docs/ConnectedAccountTradingPair.md)
 - [ConnectedAccountTradingPairSupportedType](docs/ConnectedAccountTradingPairSupportedType.md)
 - [ConnectedAccountTradingPairsResponse](docs/ConnectedAccountTradingPairsResponse.md)
 - [ConnectedAccountType](docs/ConnectedAccountType.md)
 - [ConnectedAccountsResponse](docs/ConnectedAccountsResponse.md)
 - [ConnectedSingleAccount](docs/ConnectedSingleAccount.md)
 - [ConnectedSingleAccountResponse](docs/ConnectedSingleAccountResponse.md)
 - [ConnectorStatusEnum](docs/ConnectorStatusEnum.md)
 - [ConnectorVerdictEnum](docs/ConnectorVerdictEnum.md)
 - [ConsoleUser](docs/ConsoleUser.md)
 - [Contact](docs/Contact.md)
 - [ContactApprovalRequest](docs/ContactApprovalRequest.md)
 - [ContactTag](docs/ContactTag.md)
 - [ContactTagAttachmentPending](docs/ContactTagAttachmentPending.md)
 - [ContactsPagedResponse](docs/ContactsPagedResponse.md)
 - [ContractAbiResponseDto](docs/ContractAbiResponseDto.md)
 - [ContractAbiResponseDtoAbiInner](docs/ContractAbiResponseDtoAbiInner.md)
 - [ContractAddressResponse](docs/ContractAddressResponse.md)
 - [ContractAttributes](docs/ContractAttributes.md)
 - [ContractDataDecodeDataType](docs/ContractDataDecodeDataType.md)
 - [ContractDataDecodeError](docs/ContractDataDecodeError.md)
 - [ContractDataDecodeRequest](docs/ContractDataDecodeRequest.md)
 - [ContractDataDecodeRequestData](docs/ContractDataDecodeRequestData.md)
 - [ContractDataDecodeResponseParams](docs/ContractDataDecodeResponseParams.md)
 - [ContractDataDecodedResponse](docs/ContractDataDecodedResponse.md)
 - [ContractDataLogDataParam](docs/ContractDataLogDataParam.md)
 - [ContractDeployRequest](docs/ContractDeployRequest.md)
 - [ContractDeployResponse](docs/ContractDeployResponse.md)
 - [ContractDoc](docs/ContractDoc.md)
 - [ContractMetadataDto](docs/ContractMetadataDto.md)
 - [ContractMethodConfig](docs/ContractMethodConfig.md)
 - [ContractMethodPattern](docs/ContractMethodPattern.md)
 - [ContractTemplateDto](docs/ContractTemplateDto.md)
 - [ContractUploadRequest](docs/ContractUploadRequest.md)
 - [ContractWithAbiDto](docs/ContractWithAbiDto.md)
 - [ConversionConfigOperation](docs/ConversionConfigOperation.md)
 - [ConversionOperationConfigParams](docs/ConversionOperationConfigParams.md)
 - [ConversionOperationExecution](docs/ConversionOperationExecution.md)
 - [ConversionOperationExecutionOutput](docs/ConversionOperationExecutionOutput.md)
 - [ConversionOperationExecutionParams](docs/ConversionOperationExecutionParams.md)
 - [ConversionOperationExecutionParamsExecutionParams](docs/ConversionOperationExecutionParamsExecutionParams.md)
 - [ConversionOperationFailure](docs/ConversionOperationFailure.md)
 - [ConversionOperationPreview](docs/ConversionOperationPreview.md)
 - [ConversionOperationPreviewOutput](docs/ConversionOperationPreviewOutput.md)
 - [ConversionOperationType](docs/ConversionOperationType.md)
 - [ConversionValidationFailure](docs/ConversionValidationFailure.md)
 - [ConvertAssetsRequest](docs/ConvertAssetsRequest.md)
 - [ConvertAssetsResponse](docs/ConvertAssetsResponse.md)
 - [Cosigner](docs/Cosigner.md)
 - [CosignerApiUser](docs/CosignerApiUser.md)
 - [CosignerVersion](docs/CosignerVersion.md)
 - [CosignerVersionInstaller](docs/CosignerVersionInstaller.md)
 - [CosignersPaginatedResponse](docs/CosignersPaginatedResponse.md)
 - [CounterpartyGroup](docs/CounterpartyGroup.md)
 - [CounterpartyGroupsPaginatedResponse](docs/CounterpartyGroupsPaginatedResponse.md)
 - [CreateAPIUser](docs/CreateAPIUser.md)
 - [CreateAddressRequest](docs/CreateAddressRequest.md)
 - [CreateAddressResponse](docs/CreateAddressResponse.md)
 - [CreateAddressesReportRequest](docs/CreateAddressesReportRequest.md)
 - [CreateAssetsRequest](docs/CreateAssetsRequest.md)
 - [CreateBlockchainRequest](docs/CreateBlockchainRequest.md)
 - [CreateBlockchainResponse](docs/CreateBlockchainResponse.md)
 - [CreateBulkSigningKeys](docs/CreateBulkSigningKeys.md)
 - [CreateBulkSigningKeysResponse](docs/CreateBulkSigningKeysResponse.md)
 - [CreateBulkTransferRequest](docs/CreateBulkTransferRequest.md)
 - [CreateConfigOperationRequest](docs/CreateConfigOperationRequest.md)
 - [CreateConnectionRequest](docs/CreateConnectionRequest.md)
 - [CreateConnectionResponse](docs/CreateConnectionResponse.md)
 - [CreateConsoleUser](docs/CreateConsoleUser.md)
 - [CreateContractRequest](docs/CreateContractRequest.md)
 - [CreateConversionConfigOperationRequest](docs/CreateConversionConfigOperationRequest.md)
 - [CreateCounterpartyGroupRequest](docs/CreateCounterpartyGroupRequest.md)
 - [CreateDisbursementConfigOperationRequest](docs/CreateDisbursementConfigOperationRequest.md)
 - [CreateEarnActionRequest](docs/CreateEarnActionRequest.md)
 - [CreateEarnActionResponse](docs/CreateEarnActionResponse.md)
 - [CreateInternalTransferRequest](docs/CreateInternalTransferRequest.md)
 - [CreateInternalWalletAssetRequest](docs/CreateInternalWalletAssetRequest.md)
 - [CreateMultichainTokenRequest](docs/CreateMultichainTokenRequest.md)
 - [CreateMultipleAccountsRequest](docs/CreateMultipleAccountsRequest.md)
 - [CreateMultipleDepositAddressesJobStatus](docs/CreateMultipleDepositAddressesJobStatus.md)
 - [CreateMultipleDepositAddressesRequest](docs/CreateMultipleDepositAddressesRequest.md)
 - [CreateMultipleVaultAccountsJobStatus](docs/CreateMultipleVaultAccountsJobStatus.md)
 - [CreateNcwConnectionRequest](docs/CreateNcwConnectionRequest.md)
 - [CreateNetworkIdRequest](docs/CreateNetworkIdRequest.md)
 - [CreateOffersRequest](docs/CreateOffersRequest.md)
 - [CreateOmnibusAddressesRequest](docs/CreateOmnibusAddressesRequest.md)
 - [CreateOmnibusAddressesResponse](docs/CreateOmnibusAddressesResponse.md)
 - [CreateOrderRequest](docs/CreateOrderRequest.md)
 - [CreatePayoutRequest](docs/CreatePayoutRequest.md)
 - [CreateQuote](docs/CreateQuote.md)
 - [CreateQuoteScopeInner](docs/CreateQuoteScopeInner.md)
 - [CreateReportRequest](docs/CreateReportRequest.md)
 - [CreateReportResponse](docs/CreateReportResponse.md)
 - [CreateSigningKeyDto](docs/CreateSigningKeyDto.md)
 - [CreateSigningKeyDtoProofOfOwnership](docs/CreateSigningKeyDtoProofOfOwnership.md)
 - [CreateTagRequest](docs/CreateTagRequest.md)
 - [CreateTempoTransferRequest](docs/CreateTempoTransferRequest.md)
 - [CreateTempoTransferResponse](docs/CreateTempoTransferResponse.md)
 - [CreateTokenRequestDto](docs/CreateTokenRequestDto.md)
 - [CreateTokenRequestDtoCreateParams](docs/CreateTokenRequestDtoCreateParams.md)
 - [CreateTransactionResponse](docs/CreateTransactionResponse.md)
 - [CreateTransferConfigOperationRequest](docs/CreateTransferConfigOperationRequest.md)
 - [CreateUserGroupResponse](docs/CreateUserGroupResponse.md)
 - [CreateValidationKeyDto](docs/CreateValidationKeyDto.md)
 - [CreateValidationKeyResponseDto](docs/CreateValidationKeyResponseDto.md)
 - [CreateVaultAccountConnectionRequest](docs/CreateVaultAccountConnectionRequest.md)
 - [CreateVaultAccountRequest](docs/CreateVaultAccountRequest.md)
 - [CreateVaultAccountsReportRequest](docs/CreateVaultAccountsReportRequest.md)
 - [CreateVaultAssetResponse](docs/CreateVaultAssetResponse.md)
 - [CreateWalletRequest](docs/CreateWalletRequest.md)
 - [CreateWebhookCustomHeadersRequest](docs/CreateWebhookCustomHeadersRequest.md)
 - [CreateWebhookMtlsConfigRequest](docs/CreateWebhookMtlsConfigRequest.md)
 - [CreateWebhookOauthRequest](docs/CreateWebhookOauthRequest.md)
 - [CreateWebhookRequest](docs/CreateWebhookRequest.md)
 - [CreateWorkflowExecutionRequestParamsInner](docs/CreateWorkflowExecutionRequestParamsInner.md)
 - [CurrentCosignerVersion](docs/CurrentCosignerVersion.md)
 - [CustomRoutingDest](docs/CustomRoutingDest.md)
 - [DAppAddressConfig](docs/DAppAddressConfig.md)
 - [DVPSettlement](docs/DVPSettlement.md)
 - [DVPSettlementType](docs/DVPSettlementType.md)
 - [DecodedLog](docs/DecodedLog.md)
 - [DecodedLog2](docs/DecodedLog2.md)
 - [DefaultNetworkRoutingDest](docs/DefaultNetworkRoutingDest.md)
 - [Delegation](docs/Delegation.md)
 - [DelegationBlockchainPositionInfo](docs/DelegationBlockchainPositionInfo.md)
 - [DelegationSummary](docs/DelegationSummary.md)
 - [DeleteApprovalApiKeyResponse](docs/DeleteApprovalApiKeyResponse.md)
 - [DeleteNetworkConnectionResponse](docs/DeleteNetworkConnectionResponse.md)
 - [DeleteNetworkIdResponse](docs/DeleteNetworkIdResponse.md)
 - [DeleteWebhookCustomHeadersResponse](docs/DeleteWebhookCustomHeadersResponse.md)
 - [DeleteWebhookMtlsConfigResponse](docs/DeleteWebhookMtlsConfigResponse.md)
 - [DeleteWebhookOauthResponse](docs/DeleteWebhookOauthResponse.md)
 - [DeployLayerZeroAdaptersRequest](docs/DeployLayerZeroAdaptersRequest.md)
 - [DeployableAddressResponse](docs/DeployableAddressResponse.md)
 - [DeployedContractNotFoundError](docs/DeployedContractNotFoundError.md)
 - [DeployedContractResponseDto](docs/DeployedContractResponseDto.md)
 - [DeployedContractsPaginatedResponse](docs/DeployedContractsPaginatedResponse.md)
 - [DepositFundsFromLinkedDDAResponse](docs/DepositFundsFromLinkedDDAResponse.md)
 - [DerivationPathConfig](docs/DerivationPathConfig.md)
 - [DesignatedSignersConfig](docs/DesignatedSignersConfig.md)
 - [Destination](docs/Destination.md)
 - [DestinationConfig](docs/DestinationConfig.md)
 - [DestinationTransferPeerPath](docs/DestinationTransferPeerPath.md)
 - [DestinationTransferPeerPathResponse](docs/DestinationTransferPeerPathResponse.md)
 - [DestinationType](docs/DestinationType.md)
 - [DirectAccess](docs/DirectAccess.md)
 - [DirectAccessProvider](docs/DirectAccessProvider.md)
 - [DirectAccessProviderInfo](docs/DirectAccessProviderInfo.md)
 - [DirectAccessResponse](docs/DirectAccessResponse.md)
 - [DirectAccessResponseInfo](docs/DirectAccessResponseInfo.md)
 - [DisbursementAmountInstruction](docs/DisbursementAmountInstruction.md)
 - [DisbursementConfigOperation](docs/DisbursementConfigOperation.md)
 - [DisbursementInstruction](docs/DisbursementInstruction.md)
 - [DisbursementInstructionOutput](docs/DisbursementInstructionOutput.md)
 - [DisbursementOperationConfigParams](docs/DisbursementOperationConfigParams.md)
 - [DisbursementOperationExecution](docs/DisbursementOperationExecution.md)
 - [DisbursementOperationExecutionOutput](docs/DisbursementOperationExecutionOutput.md)
 - [DisbursementOperationExecutionParams](docs/DisbursementOperationExecutionParams.md)
 - [DisbursementOperationExecutionParamsExecutionParams](docs/DisbursementOperationExecutionParamsExecutionParams.md)
 - [DisbursementOperationInput](docs/DisbursementOperationInput.md)
 - [DisbursementOperationPreview](docs/DisbursementOperationPreview.md)
 - [DisbursementOperationPreviewOutput](docs/DisbursementOperationPreviewOutput.md)
 - [DisbursementOperationPreviewOutputInstructionSetInner](docs/DisbursementOperationPreviewOutputInstructionSetInner.md)
 - [DisbursementOperationType](docs/DisbursementOperationType.md)
 - [DisbursementPercentageInstruction](docs/DisbursementPercentageInstruction.md)
 - [DisbursementValidationFailure](docs/DisbursementValidationFailure.md)
 - [DispatchPayoutResponse](docs/DispatchPayoutResponse.md)
 - [DraftResponse](docs/DraftResponse.md)
 - [DraftReviewAndValidationResponse](docs/DraftReviewAndValidationResponse.md)
 - [DropTransactionRequest](docs/DropTransactionRequest.md)
 - [DropTransactionResponse](docs/DropTransactionResponse.md)
 - [DtccOnboardingRejectPayload](docs/DtccOnboardingRejectPayload.md)
 - [DvnConfig](docs/DvnConfig.md)
 - [DvnConfigWithConfirmations](docs/DvnConfigWithConfirmations.md)
 - [EVMTokenCreateParamsDto](docs/EVMTokenCreateParamsDto.md)
 - [EarnAsset](docs/EarnAsset.md)
 - [EarnCurator](docs/EarnCurator.md)
 - [EarnMetadata](docs/EarnMetadata.md)
 - [EarnProvider](docs/EarnProvider.md)
 - [EditGasStationConfigurationResponse](docs/EditGasStationConfigurationResponse.md)
 - [EffectiveUtxoSelectionConfig](docs/EffectiveUtxoSelectionConfig.md)
 - [EmbeddedWallet](docs/EmbeddedWallet.md)
 - [EmbeddedWalletAccount](docs/EmbeddedWalletAccount.md)
 - [EmbeddedWalletAddressDetails](docs/EmbeddedWalletAddressDetails.md)
 - [EmbeddedWalletAlgoritm](docs/EmbeddedWalletAlgoritm.md)
 - [EmbeddedWalletAssetBalance](docs/EmbeddedWalletAssetBalance.md)
 - [EmbeddedWalletAssetResponse](docs/EmbeddedWalletAssetResponse.md)
 - [EmbeddedWalletAssetRewardInfo](docs/EmbeddedWalletAssetRewardInfo.md)
 - [EmbeddedWalletDevice](docs/EmbeddedWalletDevice.md)
 - [EmbeddedWalletDeviceKeySetupResponse](docs/EmbeddedWalletDeviceKeySetupResponse.md)
 - [EmbeddedWalletDeviceKeySetupResponseSetupStatusInner](docs/EmbeddedWalletDeviceKeySetupResponseSetupStatusInner.md)
 - [EmbeddedWalletLatestBackupKey](docs/EmbeddedWalletLatestBackupKey.md)
 - [EmbeddedWalletLatestBackupResponse](docs/EmbeddedWalletLatestBackupResponse.md)
 - [EmbeddedWalletPaginatedAddressesResponse](docs/EmbeddedWalletPaginatedAddressesResponse.md)
 - [EmbeddedWalletPaginatedAssetsResponse](docs/EmbeddedWalletPaginatedAssetsResponse.md)
 - [EmbeddedWalletPaginatedDevicesResponse](docs/EmbeddedWalletPaginatedDevicesResponse.md)
 - [EmbeddedWalletPaginatedWalletsResponse](docs/EmbeddedWalletPaginatedWalletsResponse.md)
 - [EmbeddedWalletRequiredAlgorithms](docs/EmbeddedWalletRequiredAlgorithms.md)
 - [EmbeddedWalletSetUpStatus](docs/EmbeddedWalletSetUpStatus.md)
 - [EmbeddedWalletSetupStatusResponse](docs/EmbeddedWalletSetupStatusResponse.md)
 - [EnableDevice](docs/EnableDevice.md)
 - [EnableWallet](docs/EnableWallet.md)
 - [EndInvestorPayload](docs/EndInvestorPayload.md)
 - [ErrorResponse](docs/ErrorResponse.md)
 - [ErrorResponseError](docs/ErrorResponseError.md)
 - [ErrorSchema](docs/ErrorSchema.md)
 - [EstimatedFeeDetails](docs/EstimatedFeeDetails.md)
 - [EstimatedNetworkFeeResponse](docs/EstimatedNetworkFeeResponse.md)
 - [EstimatedTransactionFeeResponse](docs/EstimatedTransactionFeeResponse.md)
 - [EthereumBlockchainData](docs/EthereumBlockchainData.md)
 - [EuropeanSEPAAddress](docs/EuropeanSEPAAddress.md)
 - [EuropeanSEPADestination](docs/EuropeanSEPADestination.md)
 - [ExchangeAccount](docs/ExchangeAccount.md)
 - [ExchangeAsset](docs/ExchangeAsset.md)
 - [ExchangeSettlementTransactionsResponse](docs/ExchangeSettlementTransactionsResponse.md)
 - [ExchangeTradingAccount](docs/ExchangeTradingAccount.md)
 - [ExchangeType](docs/ExchangeType.md)
 - [ExecutionConversionOperation](docs/ExecutionConversionOperation.md)
 - [ExecutionDisbursementOperation](docs/ExecutionDisbursementOperation.md)
 - [ExecutionOperationStatus](docs/ExecutionOperationStatus.md)
 - [ExecutionRequestBaseDetails](docs/ExecutionRequestBaseDetails.md)
 - [ExecutionRequestDetails](docs/ExecutionRequestDetails.md)
 - [ExecutionRequestDetailsType](docs/ExecutionRequestDetailsType.md)
 - [ExecutionResponseBaseDetails](docs/ExecutionResponseBaseDetails.md)
 - [ExecutionResponseDetails](docs/ExecutionResponseDetails.md)
 - [ExecutionScreeningOperation](docs/ExecutionScreeningOperation.md)
 - [ExecutionStepError](docs/ExecutionStepError.md)
 - [ExecutionStepStatusEnum](docs/ExecutionStepStatusEnum.md)
 - [ExecutionStepType](docs/ExecutionStepType.md)
 - [ExecutionTransferOperation](docs/ExecutionTransferOperation.md)
 - [Exposure](docs/Exposure.md)
 - [ExternalAccount](docs/ExternalAccount.md)
 - [ExternalAccountLocalBankAfrica](docs/ExternalAccountLocalBankAfrica.md)
 - [ExternalAccountMobileMoney](docs/ExternalAccountMobileMoney.md)
 - [ExternalAccountMobileMoneyProvider](docs/ExternalAccountMobileMoneyProvider.md)
 - [ExternalAccountMobileMoneyType](docs/ExternalAccountMobileMoneyType.md)
 - [ExternalAccountSenderInformation](docs/ExternalAccountSenderInformation.md)
 - [ExternalAccountType](docs/ExternalAccountType.md)
 - [ExternalWalletAsset](docs/ExternalWalletAsset.md)
 - [ExtraParameters](docs/ExtraParameters.md)
 - [Failure](docs/Failure.md)
 - [FailureReason](docs/FailureReason.md)
 - [FedwireAddress](docs/FedwireAddress.md)
 - [FedwireDestination](docs/FedwireDestination.md)
 - [FedwirePaymentInfo](docs/FedwirePaymentInfo.md)
 - [Fee](docs/Fee.md)
 - [FeeBreakdown](docs/FeeBreakdown.md)
 - [FeeInfo](docs/FeeInfo.md)
 - [FeeLevel](docs/FeeLevel.md)
 - [FeePayerInfo](docs/FeePayerInfo.md)
 - [FeePropertiesDetails](docs/FeePropertiesDetails.md)
 - [FeeTypeEnum](docs/FeeTypeEnum.md)
 - [FetchAbiRequestDto](docs/FetchAbiRequestDto.md)
 - [FiatAccount](docs/FiatAccount.md)
 - [FiatAccountType](docs/FiatAccountType.md)
 - [FiatAsset](docs/FiatAsset.md)
 - [FiatDestination](docs/FiatDestination.md)
 - [FiatPaymentMetadata](docs/FiatPaymentMetadata.md)
 - [FiatTransfer](docs/FiatTransfer.md)
 - [FixedAmountTypeEnum](docs/FixedAmountTypeEnum.md)
 - [FixedFee](docs/FixedFee.md)
 - [FlowDirection](docs/FlowDirection.md)
 - [FokTimeInForce](docs/FokTimeInForce.md)
 - [FpsHkAddress](docs/FpsHkAddress.md)
 - [FpsHkDestination](docs/FpsHkDestination.md)
 - [FpsHkPaymentInfo](docs/FpsHkPaymentInfo.md)
 - [FpsUkAddress](docs/FpsUkAddress.md)
 - [FpsUkDestination](docs/FpsUkDestination.md)
 - [FpsUkPaymentInfo](docs/FpsUkPaymentInfo.md)
 - [FreezeTransactionResponse](docs/FreezeTransactionResponse.md)
 - [FunctionDoc](docs/FunctionDoc.md)
 - [Funds](docs/Funds.md)
 - [FundsAssessment](docs/FundsAssessment.md)
 - [FundsAssessmentStatus](docs/FundsAssessmentStatus.md)
 - [FundsAssessmentSummary](docs/FundsAssessmentSummary.md)
 - [FundsBalance](docs/FundsBalance.md)
 - [FundsFeeCheck](docs/FundsFeeCheck.md)
 - [FundsIssue](docs/FundsIssue.md)
 - [GasStationConfiguration](docs/GasStationConfiguration.md)
 - [GasStationConfigurationResponse](docs/GasStationConfigurationResponse.md)
 - [GasStationPropertiesResponse](docs/GasStationPropertiesResponse.md)
 - [GaslessInfo](docs/GaslessInfo.md)
 - [GasslessStandardConfigurations](docs/GasslessStandardConfigurations.md)
 - [GasslessStandardConfigurationsGaslessStandardConfigurationsValue](docs/GasslessStandardConfigurationsGaslessStandardConfigurationsValue.md)
 - [GenieChatMessage](docs/GenieChatMessage.md)
 - [GenieCreateSessionResponse](docs/GenieCreateSessionResponse.md)
 - [GenieSendMessageRequest](docs/GenieSendMessageRequest.md)
 - [GetAPIUsersResponse](docs/GetAPIUsersResponse.md)
 - [GetActionResponse](docs/GetActionResponse.md)
 - [GetActionsResponse](docs/GetActionsResponse.md)
 - [GetAuditLogsResponse](docs/GetAuditLogsResponse.md)
 - [GetAutomationSettingsResponse](docs/GetAutomationSettingsResponse.md)
 - [GetBillingInfoResponse](docs/GetBillingInfoResponse.md)
 - [GetBlockchainByIdResponse](docs/GetBlockchainByIdResponse.md)
 - [GetBulkSigningKeysJobsResponse](docs/GetBulkSigningKeysJobsResponse.md)
 - [GetByorkVerdictResponse](docs/GetByorkVerdictResponse.md)
 - [GetConnectedAccountsCredentialsPublicKeyResponse](docs/GetConnectedAccountsCredentialsPublicKeyResponse.md)
 - [GetConnectionsResponse](docs/GetConnectionsResponse.md)
 - [GetConsoleUsersResponse](docs/GetConsoleUsersResponse.md)
 - [GetDeployableAddressRequest](docs/GetDeployableAddressRequest.md)
 - [GetExchangeAccountsCredentialsPublicKeyResponse](docs/GetExchangeAccountsCredentialsPublicKeyResponse.md)
 - [GetFilterParameter](docs/GetFilterParameter.md)
 - [GetFindingsExternalResponse](docs/GetFindingsExternalResponse.md)
 - [GetLayerZeroDvnConfigResponse](docs/GetLayerZeroDvnConfigResponse.md)
 - [GetLayerZeroPeersResponse](docs/GetLayerZeroPeersResponse.md)
 - [GetLinkedCollectionsPaginatedResponse](docs/GetLinkedCollectionsPaginatedResponse.md)
 - [GetMaxBipIndexUsedResponse](docs/GetMaxBipIndexUsedResponse.md)
 - [GetMaxSpendableAmountResponse](docs/GetMaxSpendableAmountResponse.md)
 - [GetMpcKeysResponse](docs/GetMpcKeysResponse.md)
 - [GetNFTsResponse](docs/GetNFTsResponse.md)
 - [GetOmnibusBalancesResponse](docs/GetOmnibusBalancesResponse.md)
 - [GetOpportunitiesResponse](docs/GetOpportunitiesResponse.md)
 - [GetOrdersResponse](docs/GetOrdersResponse.md)
 - [GetOtaStatusResponse](docs/GetOtaStatusResponse.md)
 - [GetOwnershipTokensResponse](docs/GetOwnershipTokensResponse.md)
 - [GetPagedExchangeAccountsResponse](docs/GetPagedExchangeAccountsResponse.md)
 - [GetPagedExchangeAccountsResponsePaging](docs/GetPagedExchangeAccountsResponsePaging.md)
 - [GetPositionsResponse](docs/GetPositionsResponse.md)
 - [GetProvidersResponse](docs/GetProvidersResponse.md)
 - [GetScreeningResultResponse](docs/GetScreeningResultResponse.md)
 - [GetSigningKeyResponseDto](docs/GetSigningKeyResponseDto.md)
 - [GetTestWalletAddressResponse](docs/GetTestWalletAddressResponse.md)
 - [GetTransactionOperation](docs/GetTransactionOperation.md)
 - [GetValidationKeyResponseDto](docs/GetValidationKeyResponseDto.md)
 - [GetWhitelistIpAddressesResponse](docs/GetWhitelistIpAddressesResponse.md)
 - [GetWorkflowResponse](docs/GetWorkflowResponse.md)
 - [GetWorkspaceStatusResponse](docs/GetWorkspaceStatusResponse.md)
 - [GleifData](docs/GleifData.md)
 - [GleifOtherLegalEntityName](docs/GleifOtherLegalEntityName.md)
 - [HttpContractDoesNotExistError](docs/HttpContractDoesNotExistError.md)
 - [IbanAddress](docs/IbanAddress.md)
 - [IbanDestination](docs/IbanDestination.md)
 - [IbanPaymentInfo](docs/IbanPaymentInfo.md)
 - [Identification](docs/Identification.md)
 - [IdentificationPolicyOverride](docs/IdentificationPolicyOverride.md)
 - [IdlType](docs/IdlType.md)
 - [InitiatorConfig](docs/InitiatorConfig.md)
 - [InitiatorConfigPattern](docs/InitiatorConfigPattern.md)
 - [InstaPayAddress](docs/InstaPayAddress.md)
 - [InstaPayDestination](docs/InstaPayDestination.md)
 - [InstaPayPaymentInfo](docs/InstaPayPaymentInfo.md)
 - [InstructionAmount](docs/InstructionAmount.md)
 - [InteracAddress](docs/InteracAddress.md)
 - [InteracDestination](docs/InteracDestination.md)
 - [InteracPaymentInfo](docs/InteracPaymentInfo.md)
 - [InternalReference](docs/InternalReference.md)
 - [InternalTransferAddress](docs/InternalTransferAddress.md)
 - [InternalTransferDestination](docs/InternalTransferDestination.md)
 - [InternalTransferResponse](docs/InternalTransferResponse.md)
 - [InvalidParamaterValueError](docs/InvalidParamaterValueError.md)
 - [InvalidTransferRequest](docs/InvalidTransferRequest.md)
 - [InvalidTransferRequestsPagedResponse](docs/InvalidTransferRequestsPagedResponse.md)
 - [InvestAssetClass](docs/InvestAssetClass.md)
 - [InvestAverageAnnualTotalReturns](docs/InvestAverageAnnualTotalReturns.md)
 - [InvestBpsFee](docs/InvestBpsFee.md)
 - [InvestCostBasisMethod](docs/InvestCostBasisMethod.md)
 - [InvestEligibility](docs/InvestEligibility.md)
 - [InvestEligibilityGranularity](docs/InvestEligibilityGranularity.md)
 - [InvestEligibilitySource](docs/InvestEligibilitySource.md)
 - [InvestEligibilityState](docs/InvestEligibilityState.md)
 - [InvestExpenseRatio](docs/InvestExpenseRatio.md)
 - [InvestFee](docs/InvestFee.md)
 - [InvestFeeType](docs/InvestFeeType.md)
 - [InvestFixedFee](docs/InvestFixedFee.md)
 - [InvestGetEligibilityResponse](docs/InvestGetEligibilityResponse.md)
 - [InvestGetPositionsResponse](docs/InvestGetPositionsResponse.md)
 - [InvestGetProductsResponse](docs/InvestGetProductsResponse.md)
 - [InvestGetProvidersResponse](docs/InvestGetProvidersResponse.md)
 - [InvestMinimumAmountRange](docs/InvestMinimumAmountRange.md)
 - [InvestOrderExecutionStep](docs/InvestOrderExecutionStep.md)
 - [InvestOrderSide](docs/InvestOrderSide.md)
 - [InvestOrderTicketDisclosures](docs/InvestOrderTicketDisclosures.md)
 - [InvestPosition](docs/InvestPosition.md)
 - [InvestPositionLatestOrder](docs/InvestPositionLatestOrder.md)
 - [InvestPositionOrderSummary](docs/InvestPositionOrderSummary.md)
 - [InvestPositionStatus](docs/InvestPositionStatus.md)
 - [InvestProduct](docs/InvestProduct.md)
 - [InvestProductDisclosures](docs/InvestProductDisclosures.md)
 - [InvestProductPerformance](docs/InvestProductPerformance.md)
 - [InvestProvider](docs/InvestProvider.md)
 - [InvestProviderDisclosures](docs/InvestProviderDisclosures.md)
 - [InvestProviderType](docs/InvestProviderType.md)
 - [InvestPurchaseType](docs/InvestPurchaseType.md)
 - [InvestSecuritiesStatus](docs/InvestSecuritiesStatus.md)
 - [InvestTradingPair](docs/InvestTradingPair.md)
 - [InvestYieldBasis](docs/InvestYieldBasis.md)
 - [IssueApiUserPairingTokenResponse](docs/IssueApiUserPairingTokenResponse.md)
 - [JobCreated](docs/JobCreated.md)
 - [JsActiveContract](docs/JsActiveContract.md)
 - [LatestCosignerVersion](docs/LatestCosignerVersion.md)
 - [LayerZeroAdapterCreateParams](docs/LayerZeroAdapterCreateParams.md)
 - [LbtPaymentInfo](docs/LbtPaymentInfo.md)
 - [LeanAbiFunction](docs/LeanAbiFunction.md)
 - [LeanContractDto](docs/LeanContractDto.md)
 - [LeanDeployedContractResponseDto](docs/LeanDeployedContractResponseDto.md)
 - [LegalEntityRegistration](docs/LegalEntityRegistration.md)
 - [LeiStatus](docs/LeiStatus.md)
 - [LimitExecutionRequestDetails](docs/LimitExecutionRequestDetails.md)
 - [LimitExecutionResponseDetails](docs/LimitExecutionResponseDetails.md)
 - [LimitTypeDetails](docs/LimitTypeDetails.md)
 - [LimitTypeEnum](docs/LimitTypeEnum.md)
 - [LinkedTokensCount](docs/LinkedTokensCount.md)
 - [ListApprovalApiKeysResponse](docs/ListApprovalApiKeysResponse.md)
 - [ListApprovalsResponse](docs/ListApprovalsResponse.md)
 - [ListAssetsResponse](docs/ListAssetsResponse.md)
 - [ListBlockchainsResponse](docs/ListBlockchainsResponse.md)
 - [ListBlockchainsResponse2](docs/ListBlockchainsResponse2.md)
 - [ListBulkTransferAssetsResponse](docs/ListBulkTransferAssetsResponse.md)
 - [ListLegalEntitiesResponse](docs/ListLegalEntitiesResponse.md)
 - [ListOmnibusAddressesResponse](docs/ListOmnibusAddressesResponse.md)
 - [ListOwnedCollectionsResponse](docs/ListOwnedCollectionsResponse.md)
 - [ListOwnedTokensResponse](docs/ListOwnedTokensResponse.md)
 - [ListUtxosResponse](docs/ListUtxosResponse.md)
 - [ListVaultsForRegistrationResponse](docs/ListVaultsForRegistrationResponse.md)
 - [LocalBankTransferAfricaAddress](docs/LocalBankTransferAfricaAddress.md)
 - [LocalBankTransferAfricaDestination](docs/LocalBankTransferAfricaDestination.md)
 - [Manifest](docs/Manifest.md)
 - [ManifestBase](docs/ManifestBase.md)
 - [ManifestOrder](docs/ManifestOrder.md)
 - [ManifestOrderInfo](docs/ManifestOrderInfo.md)
 - [ManifestQuote](docs/ManifestQuote.md)
 - [ManifestQuoteInfo](docs/ManifestQuoteInfo.md)
 - [MarketExecutionRequestDetails](docs/MarketExecutionRequestDetails.md)
 - [MarketExecutionResponseDetails](docs/MarketExecutionResponseDetails.md)
 - [MarketRequoteRequestDetails](docs/MarketRequoteRequestDetails.md)
 - [MarketRequoteTypeEnum](docs/MarketRequoteTypeEnum.md)
 - [MarketTypeDetails](docs/MarketTypeDetails.md)
 - [MarketTypeEnum](docs/MarketTypeEnum.md)
 - [MediaEntityResponse](docs/MediaEntityResponse.md)
 - [MergeStakeAccountsRequest](docs/MergeStakeAccountsRequest.md)
 - [MergeStakeAccountsResponse](docs/MergeStakeAccountsResponse.md)
 - [MobileMoneyAddress](docs/MobileMoneyAddress.md)
 - [MobileMoneyDestination](docs/MobileMoneyDestination.md)
 - [ModifySigningKeyAgentIdDto](docs/ModifySigningKeyAgentIdDto.md)
 - [ModifySigningKeyDto](docs/ModifySigningKeyDto.md)
 - [ModifyValidationKeyDto](docs/ModifyValidationKeyDto.md)
 - [MomoPaymentInfo](docs/MomoPaymentInfo.md)
 - [MpcKey](docs/MpcKey.md)
 - [MultichainDeploymentMetadata](docs/MultichainDeploymentMetadata.md)
 - [NequiAddress](docs/NequiAddress.md)
 - [NequiDestination](docs/NequiDestination.md)
 - [NequiPaymentInfo](docs/NequiPaymentInfo.md)
 - [NetworkChannel](docs/NetworkChannel.md)
 - [NetworkConnection](docs/NetworkConnection.md)
 - [NetworkConnectionResponse](docs/NetworkConnectionResponse.md)
 - [NetworkConnectionRoutingPolicyValue](docs/NetworkConnectionRoutingPolicyValue.md)
 - [NetworkConnectionStatus](docs/NetworkConnectionStatus.md)
 - [NetworkFee](docs/NetworkFee.md)
 - [NetworkId](docs/NetworkId.md)
 - [NetworkIdResponse](docs/NetworkIdResponse.md)
 - [NetworkIdRoutingPolicyValue](docs/NetworkIdRoutingPolicyValue.md)
 - [NetworkRecord](docs/NetworkRecord.md)
 - [NewAddress](docs/NewAddress.md)
 - [NoneNetworkRoutingDest](docs/NoneNetworkRoutingDest.md)
 - [NotFoundException](docs/NotFoundException.md)
 - [Notification](docs/Notification.md)
 - [NotificationAttempt](docs/NotificationAttempt.md)
 - [NotificationAttemptsPaginatedResponse](docs/NotificationAttemptsPaginatedResponse.md)
 - [NotificationPaginatedResponse](docs/NotificationPaginatedResponse.md)
 - [NotificationStatus](docs/NotificationStatus.md)
 - [NotificationWithData](docs/NotificationWithData.md)
 - [Offer](docs/Offer.md)
 - [OfferResponse](docs/OfferResponse.md)
 - [OfferResponseAccepted](docs/OfferResponseAccepted.md)
 - [OfferResponseAllocationAccept](docs/OfferResponseAllocationAccept.md)
 - [OfferResponseAllocationReject](docs/OfferResponseAllocationReject.md)
 - [OfferResponseAllocationWithdraw](docs/OfferResponseAllocationWithdraw.md)
 - [OfferResponseDtccOnboardingAccept](docs/OfferResponseDtccOnboardingAccept.md)
 - [OfferResponseDtccOnboardingReject](docs/OfferResponseDtccOnboardingReject.md)
 - [OfferResponseTradewebAccept](docs/OfferResponseTradewebAccept.md)
 - [OfferResponseTradewebReject](docs/OfferResponseTradewebReject.md)
 - [OfferResponseTransferAccept](docs/OfferResponseTransferAccept.md)
 - [OfferResponseTransferReject](docs/OfferResponseTransferReject.md)
 - [OfferResponseTransferWithdraw](docs/OfferResponseTransferWithdraw.md)
 - [OffersResponse](docs/OffersResponse.md)
 - [OmnibusAddress](docs/OmnibusAddress.md)
 - [OmnibusAddressAmount](docs/OmnibusAddressAmount.md)
 - [OmnibusAddressBalances](docs/OmnibusAddressBalances.md)
 - [OmnibusAssetBalance](docs/OmnibusAssetBalance.md)
 - [OnchainEvent](docs/OnchainEvent.md)
 - [OnchainEventsPagedResponse](docs/OnchainEventsPagedResponse.md)
 - [OnchainTransaction](docs/OnchainTransaction.md)
 - [OnchainTransaction2](docs/OnchainTransaction2.md)
 - [OnchainTransactionsPagedResponse](docs/OnchainTransactionsPagedResponse.md)
 - [OnchainTransactionsPagedResponse2](docs/OnchainTransactionsPagedResponse2.md)
 - [OnchainTransferEvent](docs/OnchainTransferEvent.md)
 - [OnchainTransfersPagedResponse](docs/OnchainTransfersPagedResponse.md)
 - [OneTimeAddress](docs/OneTimeAddress.md)
 - [OneTimeAddressAccount](docs/OneTimeAddressAccount.md)
 - [OneTimeAddressPeerType](docs/OneTimeAddressPeerType.md)
 - [OneTimeAddressReference](docs/OneTimeAddressReference.md)
 - [OperationExecutionFailure](docs/OperationExecutionFailure.md)
 - [Opportunity](docs/Opportunity.md)
 - [OrderDetails](docs/OrderDetails.md)
 - [OrderExecutionStep](docs/OrderExecutionStep.md)
 - [OrderRequirementAllowedFileType](docs/OrderRequirementAllowedFileType.md)
 - [OrderRequirementDetails](docs/OrderRequirementDetails.md)
 - [OrderRequirementFile](docs/OrderRequirementFile.md)
 - [OrderSide](docs/OrderSide.md)
 - [OrderStatus](docs/OrderStatus.md)
 - [OrderSummary](docs/OrderSummary.md)
 - [PaginatedAddressResponse](docs/PaginatedAddressResponse.md)
 - [PaginatedAddressResponsePaging](docs/PaginatedAddressResponsePaging.md)
 - [PaginatedAssetWalletResponse](docs/PaginatedAssetWalletResponse.md)
 - [PaginatedAssetWalletResponsePaging](docs/PaginatedAssetWalletResponsePaging.md)
 - [PaginatedAssetsResponse](docs/PaginatedAssetsResponse.md)
 - [Paging](docs/Paging.md)
 - [PairApiUserRequest](docs/PairApiUserRequest.md)
 - [PairApiUserResponse](docs/PairApiUserResponse.md)
 - [Parameter](docs/Parameter.md)
 - [ParameterWithValue](docs/ParameterWithValue.md)
 - [ParticipantOnboardingPayload](docs/ParticipantOnboardingPayload.md)
 - [ParticipantRelationshipType](docs/ParticipantRelationshipType.md)
 - [ParticipantsIdentification](docs/ParticipantsIdentification.md)
 - [ParticipantsIdentificationPolicy](docs/ParticipantsIdentificationPolicy.md)
 - [PayeeAccount](docs/PayeeAccount.md)
 - [PayeeAccountResponse](docs/PayeeAccountResponse.md)
 - [PayeeAccountType](docs/PayeeAccountType.md)
 - [PayidAddress](docs/PayidAddress.md)
 - [PayidDestination](docs/PayidDestination.md)
 - [PayidPaymentInfo](docs/PayidPaymentInfo.md)
 - [PaymentAccount](docs/PaymentAccount.md)
 - [PaymentAccountResponse](docs/PaymentAccountResponse.md)
 - [PaymentAccountType](docs/PaymentAccountType.md)
 - [PaymentInstructions](docs/PaymentInstructions.md)
 - [PaymentInstructionsOneOf](docs/PaymentInstructionsOneOf.md)
 - [PaymentRedirect](docs/PaymentRedirect.md)
 - [PayoutInitMethod](docs/PayoutInitMethod.md)
 - [PayoutInstruction](docs/PayoutInstruction.md)
 - [PayoutInstructionResponse](docs/PayoutInstructionResponse.md)
 - [PayoutInstructionState](docs/PayoutInstructionState.md)
 - [PayoutResponse](docs/PayoutResponse.md)
 - [PayoutState](docs/PayoutState.md)
 - [PayoutStatus](docs/PayoutStatus.md)
 - [PeerAdapterInfo](docs/PeerAdapterInfo.md)
 - [PeerType](docs/PeerType.md)
 - [PersonalEntityTypeEnum](docs/PersonalEntityTypeEnum.md)
 - [PersonalIdentification](docs/PersonalIdentification.md)
 - [PersonalIdentificationDocument](docs/PersonalIdentificationDocument.md)
 - [PersonalIdentificationFullName](docs/PersonalIdentificationFullName.md)
 - [PersonalIdentificationType](docs/PersonalIdentificationType.md)
 - [PesonetAddress](docs/PesonetAddress.md)
 - [PesonetDestination](docs/PesonetDestination.md)
 - [PesonetPaymentInfo](docs/PesonetPaymentInfo.md)
 - [PixAddress](docs/PixAddress.md)
 - [PixDestination](docs/PixDestination.md)
 - [PixPaymentInfo](docs/PixPaymentInfo.md)
 - [PlatformAccount](docs/PlatformAccount.md)
 - [PlatformPeerType](docs/PlatformPeerType.md)
 - [Players](docs/Players.md)
 - [PolicyAndValidationResponse](docs/PolicyAndValidationResponse.md)
 - [PolicyCheckResult](docs/PolicyCheckResult.md)
 - [PolicyCurrency](docs/PolicyCurrency.md)
 - [PolicyMetadataEntry](docs/PolicyMetadataEntry.md)
 - [PolicyOperator](docs/PolicyOperator.md)
 - [PolicyResponse](docs/PolicyResponse.md)
 - [PolicyReview](docs/PolicyReview.md)
 - [PolicyRule](docs/PolicyRule.md)
 - [PolicyRuleCheckResult](docs/PolicyRuleCheckResult.md)
 - [PolicyRuleError](docs/PolicyRuleError.md)
 - [PolicyRuleQuotaParticipant](docs/PolicyRuleQuotaParticipant.md)
 - [PolicyRuleQuotaRequest](docs/PolicyRuleQuotaRequest.md)
 - [PolicyRuleQuotaResponse](docs/PolicyRuleQuotaResponse.md)
 - [PolicyStatus](docs/PolicyStatus.md)
 - [PolicyTag](docs/PolicyTag.md)
 - [PolicyType](docs/PolicyType.md)
 - [PolicyValidation](docs/PolicyValidation.md)
 - [PolicyVerdictActionEnum](docs/PolicyVerdictActionEnum.md)
 - [PolicyVerdictActionEnum2](docs/PolicyVerdictActionEnum2.md)
 - [Position](docs/Position.md)
 - [Position2](docs/Position2.md)
 - [PositionRelatedTransaction](docs/PositionRelatedTransaction.md)
 - [PostTradeSettlement](docs/PostTradeSettlement.md)
 - [PostTradeSettlementType](docs/PostTradeSettlementType.md)
 - [PostalAddress](docs/PostalAddress.md)
 - [PreScreening](docs/PreScreening.md)
 - [PrefundedSettlement](docs/PrefundedSettlement.md)
 - [PrefundedSettlementType](docs/PrefundedSettlementType.md)
 - [PricingSide](docs/PricingSide.md)
 - [ProgramCallConfig](docs/ProgramCallConfig.md)
 - [ProgramCallDecodedDataItem](docs/ProgramCallDecodedDataItem.md)
 - [Provider](docs/Provider.md)
 - [ProvidersListResponse](docs/ProvidersListResponse.md)
 - [PublicKeyInformation](docs/PublicKeyInformation.md)
 - [PublishDraftRequest](docs/PublishDraftRequest.md)
 - [PublishResult](docs/PublishResult.md)
 - [QuorumApprovalState](docs/QuorumApprovalState.md)
 - [QuorumGroup](docs/QuorumGroup.md)
 - [QuorumRequestState](docs/QuorumRequestState.md)
 - [QuorumRuleset](docs/QuorumRuleset.md)
 - [QuorumStatus](docs/QuorumStatus.md)
 - [QuorumStatusQuorum](docs/QuorumStatusQuorum.md)
 - [QuorumUser](docs/QuorumUser.md)
 - [Quote](docs/Quote.md)
 - [QuoteExecutionRequestDetails](docs/QuoteExecutionRequestDetails.md)
 - [QuoteExecutionStep](docs/QuoteExecutionStep.md)
 - [QuoteExecutionTypeDetails](docs/QuoteExecutionTypeDetails.md)
 - [QuoteExecutionTypeEnum](docs/QuoteExecutionTypeEnum.md)
 - [QuoteExecutionWithRequoteRequestDetails](docs/QuoteExecutionWithRequoteRequestDetails.md)
 - [QuoteExecutionWithRequoteResponseDetails](docs/QuoteExecutionWithRequoteResponseDetails.md)
 - [QuoteOffer](docs/QuoteOffer.md)
 - [QuoteOfferType](docs/QuoteOfferType.md)
 - [QuotesResponse](docs/QuotesResponse.md)
 - [Rate](docs/Rate.md)
 - [RateOffer](docs/RateOffer.md)
 - [RateOfferType](docs/RateOfferType.md)
 - [RatesRequest](docs/RatesRequest.md)
 - [RatesResponse](docs/RatesResponse.md)
 - [ReQuoteDetails](docs/ReQuoteDetails.md)
 - [ReQuoteDetailsReQuote](docs/ReQuoteDetailsReQuote.md)
 - [ReadAbiFunction](docs/ReadAbiFunction.md)
 - [ReadCallFunctionDto](docs/ReadCallFunctionDto.md)
 - [ReadCallFunctionDtoAbiFunction](docs/ReadCallFunctionDtoAbiFunction.md)
 - [ReadOnlyDraftResponse](docs/ReadOnlyDraftResponse.md)
 - [ReadOnlyDraftReviewAndValidationResponse](docs/ReadOnlyDraftReviewAndValidationResponse.md)
 - [ReasonForPaymentEnum](docs/ReasonForPaymentEnum.md)
 - [RecipientHandle](docs/RecipientHandle.md)
 - [RedeemFundsToLinkedDDAResponse](docs/RedeemFundsToLinkedDDAResponse.md)
 - [RegisterApprovalApiKeyRequest](docs/RegisterApprovalApiKeyRequest.md)
 - [RegisterApprovalApiKeyResponse](docs/RegisterApprovalApiKeyResponse.md)
 - [RegisterLegalEntityRequest](docs/RegisterLegalEntityRequest.md)
 - [RegisterNewAssetRequest](docs/RegisterNewAssetRequest.md)
 - [RegisterTempoOmnibusResponse](docs/RegisterTempoOmnibusResponse.md)
 - [ReissueMultichainTokenRequest](docs/ReissueMultichainTokenRequest.md)
 - [RelatedRequest](docs/RelatedRequest.md)
 - [RelatedTransaction](docs/RelatedTransaction.md)
 - [RemoveCollateralRequestBody](docs/RemoveCollateralRequestBody.md)
 - [RemoveLayerZeroAdapterFailedResult](docs/RemoveLayerZeroAdapterFailedResult.md)
 - [RemoveLayerZeroAdaptersRequest](docs/RemoveLayerZeroAdaptersRequest.md)
 - [RemoveLayerZeroAdaptersResponse](docs/RemoveLayerZeroAdaptersResponse.md)
 - [RemoveLayerZeroPeersRequest](docs/RemoveLayerZeroPeersRequest.md)
 - [RemoveLayerZeroPeersResponse](docs/RemoveLayerZeroPeersResponse.md)
 - [RenameConnectedAccountRequest](docs/RenameConnectedAccountRequest.md)
 - [RenameConnectedAccountResponse](docs/RenameConnectedAccountResponse.md)
 - [RenameCosigner](docs/RenameCosigner.md)
 - [RenameVaultAccountResponse](docs/RenameVaultAccountResponse.md)
 - [ReopenFindingRequest](docs/ReopenFindingRequest.md)
 - [ReportConflictResponse](docs/ReportConflictResponse.md)
 - [ReportJob](docs/ReportJob.md)
 - [ReportJobLinks](docs/ReportJobLinks.md)
 - [ReportJobResponse](docs/ReportJobResponse.md)
 - [ReportListResponse](docs/ReportListResponse.md)
 - [ReportOutputFormat](docs/ReportOutputFormat.md)
 - [ReportStatus](docs/ReportStatus.md)
 - [ReportType](docs/ReportType.md)
 - [RescreenTransactionRequest](docs/RescreenTransactionRequest.md)
 - [RescreenTransactionResponse](docs/RescreenTransactionResponse.md)
 - [ResendByQueryRequest](docs/ResendByQueryRequest.md)
 - [ResendByQueryResponse](docs/ResendByQueryResponse.md)
 - [ResendFailedNotificationsJobStatusResponse](docs/ResendFailedNotificationsJobStatusResponse.md)
 - [ResendFailedNotificationsRequest](docs/ResendFailedNotificationsRequest.md)
 - [ResendFailedNotificationsResponse](docs/ResendFailedNotificationsResponse.md)
 - [ResendNotificationsByResourceIdRequest](docs/ResendNotificationsByResourceIdRequest.md)
 - [ResendTransactionWebhooksRequest](docs/ResendTransactionWebhooksRequest.md)
 - [ResendWebhooksByTransactionIdResponse](docs/ResendWebhooksByTransactionIdResponse.md)
 - [ResendWebhooksResponse](docs/ResendWebhooksResponse.md)
 - [RespondToConnectionRequest](docs/RespondToConnectionRequest.md)
 - [RetryRequoteRequestDetails](docs/RetryRequoteRequestDetails.md)
 - [RetryRequoteTypeEnum](docs/RetryRequoteTypeEnum.md)
 - [RevokeWebhookOauthKeyRequest](docs/RevokeWebhookOauthKeyRequest.md)
 - [RevokeWebhookOauthKeyResponse](docs/RevokeWebhookOauthKeyResponse.md)
 - [RewardInfo](docs/RewardInfo.md)
 - [RewardsInfo](docs/RewardsInfo.md)
 - [RiskLevelEnum](docs/RiskLevelEnum.md)
 - [RoleDetails](docs/RoleDetails.md)
 - [RoleDetails2](docs/RoleDetails2.md)
 - [RoleFeeInfo](docs/RoleFeeInfo.md)
 - [RoleGrantee](docs/RoleGrantee.md)
 - [RotateWebhookOauthKeyResponse](docs/RotateWebhookOauthKeyResponse.md)
 - [Rule](docs/Rule.md)
 - [RuleActionEnum](docs/RuleActionEnum.md)
 - [RuleCondition](docs/RuleCondition.md)
 - [RuleConditionOperatorEnum](docs/RuleConditionOperatorEnum.md)
 - [RuleSet](docs/RuleSet.md)
 - [RulesetQuorum](docs/RulesetQuorum.md)
 - [SEPAAddress](docs/SEPAAddress.md)
 - [SEPADestination](docs/SEPADestination.md)
 - [SOLAccount](docs/SOLAccount.md)
 - [SOLAccountWithValue](docs/SOLAccountWithValue.md)
 - [SaveAutomationSettingsResponse](docs/SaveAutomationSettingsResponse.md)
 - [ScopeItem](docs/ScopeItem.md)
 - [ScopeItemFailure](docs/ScopeItemFailure.md)
 - [ScreeningAlertExposureTypeEnum](docs/ScreeningAlertExposureTypeEnum.md)
 - [ScreeningAmlAlert](docs/ScreeningAmlAlert.md)
 - [ScreeningAmlMatchedRule](docs/ScreeningAmlMatchedRule.md)
 - [ScreeningAmlResult](docs/ScreeningAmlResult.md)
 - [ScreeningConfigurationsRequest](docs/ScreeningConfigurationsRequest.md)
 - [ScreeningInput](docs/ScreeningInput.md)
 - [ScreeningMetadataConfig](docs/ScreeningMetadataConfig.md)
 - [ScreeningOperationEnum](docs/ScreeningOperationEnum.md)
 - [ScreeningOperationExecution](docs/ScreeningOperationExecution.md)
 - [ScreeningOperationExecutionOutput](docs/ScreeningOperationExecutionOutput.md)
 - [ScreeningOperationFailure](docs/ScreeningOperationFailure.md)
 - [ScreeningOperationType](docs/ScreeningOperationType.md)
 - [ScreeningOutcomeEnum](docs/ScreeningOutcomeEnum.md)
 - [ScreeningPayload](docs/ScreeningPayload.md)
 - [ScreeningPolicyAmount](docs/ScreeningPolicyAmount.md)
 - [ScreeningPolicyAmountRange](docs/ScreeningPolicyAmountRange.md)
 - [ScreeningPolicyCurrency](docs/ScreeningPolicyCurrency.md)
 - [ScreeningPolicyResponse](docs/ScreeningPolicyResponse.md)
 - [ScreeningProviderRulesConfigurationResponse](docs/ScreeningProviderRulesConfigurationResponse.md)
 - [ScreeningStatusEnum](docs/ScreeningStatusEnum.md)
 - [ScreeningTRLinkAmount](docs/ScreeningTRLinkAmount.md)
 - [ScreeningTRLinkMissingTrmDecision](docs/ScreeningTRLinkMissingTrmDecision.md)
 - [ScreeningTRLinkMissingTrmRule](docs/ScreeningTRLinkMissingTrmRule.md)
 - [ScreeningTRLinkPostScreeningRule](docs/ScreeningTRLinkPostScreeningRule.md)
 - [ScreeningTRLinkPrescreeningRule](docs/ScreeningTRLinkPrescreeningRule.md)
 - [ScreeningTRLinkRuleBase](docs/ScreeningTRLinkRuleBase.md)
 - [ScreeningTravelRuleMatchedRule](docs/ScreeningTravelRuleMatchedRule.md)
 - [ScreeningTravelRulePrescreeningRule](docs/ScreeningTravelRulePrescreeningRule.md)
 - [ScreeningTravelRuleResult](docs/ScreeningTravelRuleResult.md)
 - [ScreeningUpdateConfigurations](docs/ScreeningUpdateConfigurations.md)
 - [ScreeningValidationFailure](docs/ScreeningValidationFailure.md)
 - [ScreeningVerdict](docs/ScreeningVerdict.md)
 - [ScreeningVerdictEnum](docs/ScreeningVerdictEnum.md)
 - [ScreeningVerdictMatchedRule](docs/ScreeningVerdictMatchedRule.md)
 - [SearchNetworkIdsResponse](docs/SearchNetworkIdsResponse.md)
 - [SecurityFinding](docs/SecurityFinding.md)
 - [SecurityFindingDetailed](docs/SecurityFindingDetailed.md)
 - [SepaPaymentInfo](docs/SepaPaymentInfo.md)
 - [SessionDTO](docs/SessionDTO.md)
 - [SessionMetadata](docs/SessionMetadata.md)
 - [SetAssetPriceRequest](docs/SetAssetPriceRequest.md)
 - [SetAutoFuelRequest](docs/SetAutoFuelRequest.md)
 - [SetConfirmationsThresholdRequest](docs/SetConfirmationsThresholdRequest.md)
 - [SetConfirmationsThresholdResponse](docs/SetConfirmationsThresholdResponse.md)
 - [SetCustomerRefIdForAddressRequest](docs/SetCustomerRefIdForAddressRequest.md)
 - [SetCustomerRefIdRequest](docs/SetCustomerRefIdRequest.md)
 - [SetLayerZeroDvnConfigRequest](docs/SetLayerZeroDvnConfigRequest.md)
 - [SetLayerZeroDvnConfigResponse](docs/SetLayerZeroDvnConfigResponse.md)
 - [SetLayerZeroPeersRequest](docs/SetLayerZeroPeersRequest.md)
 - [SetLayerZeroPeersResponse](docs/SetLayerZeroPeersResponse.md)
 - [SetNetworkIdDiscoverabilityRequest](docs/SetNetworkIdDiscoverabilityRequest.md)
 - [SetNetworkIdNameRequest](docs/SetNetworkIdNameRequest.md)
 - [SetNetworkIdResponse](docs/SetNetworkIdResponse.md)
 - [SetNetworkIdRoutingPolicyRequest](docs/SetNetworkIdRoutingPolicyRequest.md)
 - [SetOtaStatusRequest](docs/SetOtaStatusRequest.md)
 - [SetOtaStatusResponse](docs/SetOtaStatusResponse.md)
 - [SetOtaStatusResponseOneOf](docs/SetOtaStatusResponseOneOf.md)
 - [SetRoutingPolicyRequest](docs/SetRoutingPolicyRequest.md)
 - [SetRoutingPolicyResponse](docs/SetRoutingPolicyResponse.md)
 - [Settlement](docs/Settlement.md)
 - [SettlementRequestBody](docs/SettlementRequestBody.md)
 - [SettlementResponse](docs/SettlementResponse.md)
 - [SettlementSourceAccount](docs/SettlementSourceAccount.md)
 - [SettlementTypeEnum](docs/SettlementTypeEnum.md)
 - [Side](docs/Side.md)
 - [SignedMessage](docs/SignedMessage.md)
 - [SignedMessageSignature](docs/SignedMessageSignature.md)
 - [SigningKeyDto](docs/SigningKeyDto.md)
 - [SimpleQuorum](docs/SimpleQuorum.md)
 - [SmartTransferApproveTerm](docs/SmartTransferApproveTerm.md)
 - [SmartTransferBadRequestResponse](docs/SmartTransferBadRequestResponse.md)
 - [SmartTransferCoinStatistic](docs/SmartTransferCoinStatistic.md)
 - [SmartTransferCreateTicket](docs/SmartTransferCreateTicket.md)
 - [SmartTransferCreateTicketTerm](docs/SmartTransferCreateTicketTerm.md)
 - [SmartTransferForbiddenResponse](docs/SmartTransferForbiddenResponse.md)
 - [SmartTransferFundDvpTicket](docs/SmartTransferFundDvpTicket.md)
 - [SmartTransferFundTerm](docs/SmartTransferFundTerm.md)
 - [SmartTransferManuallyFundTerm](docs/SmartTransferManuallyFundTerm.md)
 - [SmartTransferNotFoundResponse](docs/SmartTransferNotFoundResponse.md)
 - [SmartTransferSetTicketExpiration](docs/SmartTransferSetTicketExpiration.md)
 - [SmartTransferSetTicketExternalId](docs/SmartTransferSetTicketExternalId.md)
 - [SmartTransferSetUserGroups](docs/SmartTransferSetUserGroups.md)
 - [SmartTransferStatistic](docs/SmartTransferStatistic.md)
 - [SmartTransferStatisticInflow](docs/SmartTransferStatisticInflow.md)
 - [SmartTransferStatisticOutflow](docs/SmartTransferStatisticOutflow.md)
 - [SmartTransferSubmitTicket](docs/SmartTransferSubmitTicket.md)
 - [SmartTransferTicket](docs/SmartTransferTicket.md)
 - [SmartTransferTicketFilteredResponse](docs/SmartTransferTicketFilteredResponse.md)
 - [SmartTransferTicketResponse](docs/SmartTransferTicketResponse.md)
 - [SmartTransferTicketTerm](docs/SmartTransferTicketTerm.md)
 - [SmartTransferTicketTermResponse](docs/SmartTransferTicketTermResponse.md)
 - [SmartTransferUpdateTicketTerm](docs/SmartTransferUpdateTicketTerm.md)
 - [SmartTransferUserGroups](docs/SmartTransferUserGroups.md)
 - [SmartTransferUserGroupsResponse](docs/SmartTransferUserGroupsResponse.md)
 - [SolParameter](docs/SolParameter.md)
 - [SolParameterWithValue](docs/SolParameterWithValue.md)
 - [SolanaBlockchainData](docs/SolanaBlockchainData.md)
 - [SolanaConfig](docs/SolanaConfig.md)
 - [SolanaInstruction](docs/SolanaInstruction.md)
 - [SolanaInstructionWithValue](docs/SolanaInstructionWithValue.md)
 - [SolanaRewardsBreakdown](docs/SolanaRewardsBreakdown.md)
 - [SolanaSimpleCreateParams](docs/SolanaSimpleCreateParams.md)
 - [SorobanCallData](docs/SorobanCallData.md)
 - [SourceConfig](docs/SourceConfig.md)
 - [SourceOfFunds](docs/SourceOfFunds.md)
 - [SourceTransferPeerPath](docs/SourceTransferPeerPath.md)
 - [SourceTransferPeerPathResponse](docs/SourceTransferPeerPathResponse.md)
 - [SpamOwnershipResponse](docs/SpamOwnershipResponse.md)
 - [SpamTokenResponse](docs/SpamTokenResponse.md)
 - [SpeiAddress](docs/SpeiAddress.md)
 - [SpeiAdvancedPaymentInfo](docs/SpeiAdvancedPaymentInfo.md)
 - [SpeiBasicPaymentInfo](docs/SpeiBasicPaymentInfo.md)
 - [SpeiDestination](docs/SpeiDestination.md)
 - [SplitRequest](docs/SplitRequest.md)
 - [SplitResponse](docs/SplitResponse.md)
 - [StEthBlockchainData](docs/StEthBlockchainData.md)
 - [StakeRequest](docs/StakeRequest.md)
 - [StakeResponse](docs/StakeResponse.md)
 - [StakingErrorSchema](docs/StakingErrorSchema.md)
 - [StakingPositionRelatedTransactionsPaginatedResponse](docs/StakingPositionRelatedTransactionsPaginatedResponse.md)
 - [StakingPositionsPaginatedResponse](docs/StakingPositionsPaginatedResponse.md)
 - [StakingProvider](docs/StakingProvider.md)
 - [Status](docs/Status.md)
 - [StellarRippleCreateParamsDto](docs/StellarRippleCreateParamsDto.md)
 - [StepConfig](docs/StepConfig.md)
 - [StepOperationConfig](docs/StepOperationConfig.md)
 - [StepResult](docs/StepResult.md)
 - [SubmitBulkTransferRequest](docs/SubmitBulkTransferRequest.md)
 - [SubmitOrderRequirementRequest](docs/SubmitOrderRequirementRequest.md)
 - [SupportedBlockChainsResponse](docs/SupportedBlockChainsResponse.md)
 - [SupportedBlockchain](docs/SupportedBlockchain.md)
 - [SwiftAddress](docs/SwiftAddress.md)
 - [SwiftDestination](docs/SwiftDestination.md)
 - [SystemMessageInfo](docs/SystemMessageInfo.md)
 - [TRLinkAPIPagedResponse](docs/TRLinkAPIPagedResponse.md)
 - [TRLinkAmount](docs/TRLinkAmount.md)
 - [TRLinkAssessTravelRuleRequest](docs/TRLinkAssessTravelRuleRequest.md)
 - [TRLinkAssessTravelRuleResponse](docs/TRLinkAssessTravelRuleResponse.md)
 - [TRLinkAssessmentDecision](docs/TRLinkAssessmentDecision.md)
 - [TRLinkAsset](docs/TRLinkAsset.md)
 - [TRLinkAssetData](docs/TRLinkAssetData.md)
 - [TRLinkAssetFormat](docs/TRLinkAssetFormat.md)
 - [TRLinkAssetsListPagedResponse](docs/TRLinkAssetsListPagedResponse.md)
 - [TRLinkBeneficiaryPii](docs/TRLinkBeneficiaryPii.md)
 - [TRLinkCancelTrmRequest](docs/TRLinkCancelTrmRequest.md)
 - [TRLinkConnectIntegrationRequest](docs/TRLinkConnectIntegrationRequest.md)
 - [TRLinkCreateCustomerRequest](docs/TRLinkCreateCustomerRequest.md)
 - [TRLinkCreateIntegrationRequest](docs/TRLinkCreateIntegrationRequest.md)
 - [TRLinkCreateTrmRequest](docs/TRLinkCreateTrmRequest.md)
 - [TRLinkCustomerIntegrationResponse](docs/TRLinkCustomerIntegrationResponse.md)
 - [TRLinkCustomerResponse](docs/TRLinkCustomerResponse.md)
 - [TRLinkDestinationTransferPeerPath](docs/TRLinkDestinationTransferPeerPath.md)
 - [TRLinkDiscoverableStatus](docs/TRLinkDiscoverableStatus.md)
 - [TRLinkFiatValue](docs/TRLinkFiatValue.md)
 - [TRLinkGeographicAddressRequest](docs/TRLinkGeographicAddressRequest.md)
 - [TRLinkGetRequiredActionsResponse](docs/TRLinkGetRequiredActionsResponse.md)
 - [TRLinkGetSupportedAssetResponse](docs/TRLinkGetSupportedAssetResponse.md)
 - [TRLinkIvms](docs/TRLinkIvms.md)
 - [TRLinkIvmsResponse](docs/TRLinkIvmsResponse.md)
 - [TRLinkJwkPublicKey](docs/TRLinkJwkPublicKey.md)
 - [TRLinkManualDecisionAction](docs/TRLinkManualDecisionAction.md)
 - [TRLinkManualDecisionDestinationDetail](docs/TRLinkManualDecisionDestinationDetail.md)
 - [TRLinkManualDecisionRequest](docs/TRLinkManualDecisionRequest.md)
 - [TRLinkManualDecisionResponse](docs/TRLinkManualDecisionResponse.md)
 - [TRLinkManualDecisionResponseStatusEnum](docs/TRLinkManualDecisionResponseStatusEnum.md)
 - [TRLinkManualDecisionSource](docs/TRLinkManualDecisionSource.md)
 - [TRLinkMissingTrmAction](docs/TRLinkMissingTrmAction.md)
 - [TRLinkMissingTrmAction2](docs/TRLinkMissingTrmAction2.md)
 - [TRLinkMissingTrmActionEnum](docs/TRLinkMissingTrmActionEnum.md)
 - [TRLinkMissingTrmDecision](docs/TRLinkMissingTrmDecision.md)
 - [TRLinkMissingTrmRule](docs/TRLinkMissingTrmRule.md)
 - [TRLinkMissingTrmRule2](docs/TRLinkMissingTrmRule2.md)
 - [TRLinkOneTimeAddress](docs/TRLinkOneTimeAddress.md)
 - [TRLinkPaging](docs/TRLinkPaging.md)
 - [TRLinkPartnerResponse](docs/TRLinkPartnerResponse.md)
 - [TRLinkPolicyResponse](docs/TRLinkPolicyResponse.md)
 - [TRLinkPostScreeningAction](docs/TRLinkPostScreeningAction.md)
 - [TRLinkPostScreeningRule](docs/TRLinkPostScreeningRule.md)
 - [TRLinkPostScreeningRule2](docs/TRLinkPostScreeningRule2.md)
 - [TRLinkPreScreeningAction](docs/TRLinkPreScreeningAction.md)
 - [TRLinkPreScreeningAction2](docs/TRLinkPreScreeningAction2.md)
 - [TRLinkPreScreeningActionEnum](docs/TRLinkPreScreeningActionEnum.md)
 - [TRLinkPreScreeningRule](docs/TRLinkPreScreeningRule.md)
 - [TRLinkPreScreeningRule2](docs/TRLinkPreScreeningRule2.md)
 - [TRLinkProviderData](docs/TRLinkProviderData.md)
 - [TRLinkProviderResult](docs/TRLinkProviderResult.md)
 - [TRLinkProviderResultWithRule](docs/TRLinkProviderResultWithRule.md)
 - [TRLinkProviderResultWithRule2](docs/TRLinkProviderResultWithRule2.md)
 - [TRLinkPublicAssetInfo](docs/TRLinkPublicAssetInfo.md)
 - [TRLinkPublicKeyResponse](docs/TRLinkPublicKeyResponse.md)
 - [TRLinkRedirectTrmRequest](docs/TRLinkRedirectTrmRequest.md)
 - [TRLinkRegistrationResult](docs/TRLinkRegistrationResult.md)
 - [TRLinkRegistrationResultFullPayload](docs/TRLinkRegistrationResultFullPayload.md)
 - [TRLinkRegistrationStatus](docs/TRLinkRegistrationStatus.md)
 - [TRLinkRegistrationStatusEnum](docs/TRLinkRegistrationStatusEnum.md)
 - [TRLinkRequiredAction](docs/TRLinkRequiredAction.md)
 - [TRLinkRequiredActionData](docs/TRLinkRequiredActionData.md)
 - [TRLinkRequiredField](docs/TRLinkRequiredField.md)
 - [TRLinkResolveActionData](docs/TRLinkResolveActionData.md)
 - [TRLinkResolveActionRequest](docs/TRLinkResolveActionRequest.md)
 - [TRLinkResult](docs/TRLinkResult.md)
 - [TRLinkResultFullPayload](docs/TRLinkResultFullPayload.md)
 - [TRLinkRuleBase](docs/TRLinkRuleBase.md)
 - [TRLinkSetDestinationTravelRuleMessageIdRequest](docs/TRLinkSetDestinationTravelRuleMessageIdRequest.md)
 - [TRLinkSetDestinationTravelRuleMessageIdResponse](docs/TRLinkSetDestinationTravelRuleMessageIdResponse.md)
 - [TRLinkSetTransactionTravelRuleMessageIdRequest](docs/TRLinkSetTransactionTravelRuleMessageIdRequest.md)
 - [TRLinkSetTransactionTravelRuleMessageIdResponse](docs/TRLinkSetTransactionTravelRuleMessageIdResponse.md)
 - [TRLinkSourceTransferPeerPath](docs/TRLinkSourceTransferPeerPath.md)
 - [TRLinkTestConnectionResponse](docs/TRLinkTestConnectionResponse.md)
 - [TRLinkThresholds](docs/TRLinkThresholds.md)
 - [TRLinkTransactionDirection](docs/TRLinkTransactionDirection.md)
 - [TRLinkTransferPeerPath](docs/TRLinkTransferPeerPath.md)
 - [TRLinkTrmDirection](docs/TRLinkTrmDirection.md)
 - [TRLinkTrmInfoResponse](docs/TRLinkTrmInfoResponse.md)
 - [TRLinkTrmScreeningStatus](docs/TRLinkTrmScreeningStatus.md)
 - [TRLinkTrmScreeningStatusEnum](docs/TRLinkTrmScreeningStatusEnum.md)
 - [TRLinkTrmStatus](docs/TRLinkTrmStatus.md)
 - [TRLinkTxnInfo](docs/TRLinkTxnInfo.md)
 - [TRLinkUpdateCustomerRequest](docs/TRLinkUpdateCustomerRequest.md)
 - [TRLinkVaspDto](docs/TRLinkVaspDto.md)
 - [TRLinkVaspGeographicAddress](docs/TRLinkVaspGeographicAddress.md)
 - [TRLinkVaspListDto](docs/TRLinkVaspListDto.md)
 - [TRLinkVaspNationalIdentification](docs/TRLinkVaspNationalIdentification.md)
 - [TRLinkVerdict](docs/TRLinkVerdict.md)
 - [TRLinkVerdictEnum](docs/TRLinkVerdictEnum.md)
 - [Tag](docs/Tag.md)
 - [TagAttachmentOperationAction](docs/TagAttachmentOperationAction.md)
 - [TagType](docs/TagType.md)
 - [TagsPagedResponse](docs/TagsPagedResponse.md)
 - [TagsSettingApprovalRequest](docs/TagsSettingApprovalRequest.md)
 - [TagsSettings](docs/TagsSettings.md)
 - [TemplatesPaginatedResponse](docs/TemplatesPaginatedResponse.md)
 - [TempoTransferDestination](docs/TempoTransferDestination.md)
 - [TempoTransferDestinationItem](docs/TempoTransferDestinationItem.md)
 - [TempoTransferSource](docs/TempoTransferSource.md)
 - [ThirdPartyRouting](docs/ThirdPartyRouting.md)
 - [TimeBasedTrigger](docs/TimeBasedTrigger.md)
 - [TimeInForce](docs/TimeInForce.md)
 - [TimePeriodConfig](docs/TimePeriodConfig.md)
 - [TimePeriodMatchType](docs/TimePeriodMatchType.md)
 - [ToCollateralTransaction](docs/ToCollateralTransaction.md)
 - [ToExchangeTransaction](docs/ToExchangeTransaction.md)
 - [TokenCollectionResponse](docs/TokenCollectionResponse.md)
 - [TokenContractSummaryResponse](docs/TokenContractSummaryResponse.md)
 - [TokenInfoNotFoundErrorResponse](docs/TokenInfoNotFoundErrorResponse.md)
 - [TokenLinkDto](docs/TokenLinkDto.md)
 - [TokenLinkDtoTokenMetadata](docs/TokenLinkDtoTokenMetadata.md)
 - [TokenLinkExistsHttpError](docs/TokenLinkExistsHttpError.md)
 - [TokenLinkNotMultichainCompatibleHttpError](docs/TokenLinkNotMultichainCompatibleHttpError.md)
 - [TokenLinkRequestDto](docs/TokenLinkRequestDto.md)
 - [TokenOwnershipResponse](docs/TokenOwnershipResponse.md)
 - [TokenOwnershipSpamUpdatePayload](docs/TokenOwnershipSpamUpdatePayload.md)
 - [TokenOwnershipStatusUpdatePayload](docs/TokenOwnershipStatusUpdatePayload.md)
 - [TokenResponse](docs/TokenResponse.md)
 - [TokensPaginatedResponse](docs/TokensPaginatedResponse.md)
 - [TotalSupplyItemDto](docs/TotalSupplyItemDto.md)
 - [TotalSupplyPagedResponse](docs/TotalSupplyPagedResponse.md)
 - [TotalSupplyPagedResponse2](docs/TotalSupplyPagedResponse2.md)
 - [TradeClass](docs/TradeClass.md)
 - [TradingAccountType](docs/TradingAccountType.md)
 - [TradingErrorSchema](docs/TradingErrorSchema.md)
 - [TradingPair](docs/TradingPair.md)
 - [TradingPairAggregation](docs/TradingPairAggregation.md)
 - [TradingPairSide](docs/TradingPairSide.md)
 - [TradingPairsListPage](docs/TradingPairsListPage.md)
 - [TradingProvider](docs/TradingProvider.md)
 - [Transaction](docs/Transaction.md)
 - [TransactionConfigurations](docs/TransactionConfigurations.md)
 - [TransactionDirection](docs/TransactionDirection.md)
 - [TransactionFee](docs/TransactionFee.md)
 - [TransactionOperation](docs/TransactionOperation.md)
 - [TransactionOperationEnum](docs/TransactionOperationEnum.md)
 - [TransactionReceiptResponse](docs/TransactionReceiptResponse.md)
 - [TransactionRequest](docs/TransactionRequest.md)
 - [TransactionRequestAmount](docs/TransactionRequestAmount.md)
 - [TransactionRequestDestination](docs/TransactionRequestDestination.md)
 - [TransactionRequestFee](docs/TransactionRequestFee.md)
 - [TransactionRequestGasLimit](docs/TransactionRequestGasLimit.md)
 - [TransactionRequestGasPrice](docs/TransactionRequestGasPrice.md)
 - [TransactionRequestNetworkFee](docs/TransactionRequestNetworkFee.md)
 - [TransactionRequestNetworkStaking](docs/TransactionRequestNetworkStaking.md)
 - [TransactionRequestPriorityFee](docs/TransactionRequestPriorityFee.md)
 - [TransactionResponse](docs/TransactionResponse.md)
 - [TransactionResponseContractCallDecodedData](docs/TransactionResponseContractCallDecodedData.md)
 - [TransactionResponseDestination](docs/TransactionResponseDestination.md)
 - [TransactionTag](docs/TransactionTag.md)
 - [TransferConfigOperation](docs/TransferConfigOperation.md)
 - [TransferDirectionEnum](docs/TransferDirectionEnum.md)
 - [TransferOperationConfigParams](docs/TransferOperationConfigParams.md)
 - [TransferOperationExecution](docs/TransferOperationExecution.md)
 - [TransferOperationExecutionOutput](docs/TransferOperationExecutionOutput.md)
 - [TransferOperationExecutionParams](docs/TransferOperationExecutionParams.md)
 - [TransferOperationExecutionParamsExecutionParams](docs/TransferOperationExecutionParamsExecutionParams.md)
 - [TransferOperationFailure](docs/TransferOperationFailure.md)
 - [TransferOperationFailureData](docs/TransferOperationFailureData.md)
 - [TransferOperationPreview](docs/TransferOperationPreview.md)
 - [TransferOperationPreviewOutput](docs/TransferOperationPreviewOutput.md)
 - [TransferOperationType](docs/TransferOperationType.md)
 - [TransferPeerPathSubType](docs/TransferPeerPathSubType.md)
 - [TransferPeerPathType](docs/TransferPeerPathType.md)
 - [TransferPeerSubTypeEnum](docs/TransferPeerSubTypeEnum.md)
 - [TransferPeerTypeEnum](docs/TransferPeerTypeEnum.md)
 - [TransferPeerTypeEnum2](docs/TransferPeerTypeEnum2.md)
 - [TransferRail](docs/TransferRail.md)
 - [TransferReceipt](docs/TransferReceipt.md)
 - [TransferRequest](docs/TransferRequest.md)
 - [TransferRequestCounts](docs/TransferRequestCounts.md)
 - [TransferRequestRow](docs/TransferRequestRow.md)
 - [TransferRequestState](docs/TransferRequestState.md)
 - [TransferRequestStateFilter](docs/TransferRequestStateFilter.md)
 - [TransferRequestStatusSummary](docs/TransferRequestStatusSummary.md)
 - [TransferRequestsPagedResponse](docs/TransferRequestsPagedResponse.md)
 - [TransferValidationFailure](docs/TransferValidationFailure.md)
 - [TravelRuleActionEnum](docs/TravelRuleActionEnum.md)
 - [TravelRuleAddress](docs/TravelRuleAddress.md)
 - [TravelRuleCreateTransactionRequest](docs/TravelRuleCreateTransactionRequest.md)
 - [TravelRuleDateAndPlaceOfBirth](docs/TravelRuleDateAndPlaceOfBirth.md)
 - [TravelRuleDirectionEnum](docs/TravelRuleDirectionEnum.md)
 - [TravelRuleGeographicAddress](docs/TravelRuleGeographicAddress.md)
 - [TravelRuleGetAllVASPsResponse](docs/TravelRuleGetAllVASPsResponse.md)
 - [TravelRuleIssuer](docs/TravelRuleIssuer.md)
 - [TravelRuleIssuers](docs/TravelRuleIssuers.md)
 - [TravelRuleLegalNameIdentifier](docs/TravelRuleLegalNameIdentifier.md)
 - [TravelRuleLegalPerson](docs/TravelRuleLegalPerson.md)
 - [TravelRuleLegalPersonNameIdentifier](docs/TravelRuleLegalPersonNameIdentifier.md)
 - [TravelRuleMatchedRule](docs/TravelRuleMatchedRule.md)
 - [TravelRuleNationalIdentification](docs/TravelRuleNationalIdentification.md)
 - [TravelRuleNaturalNameIdentifier](docs/TravelRuleNaturalNameIdentifier.md)
 - [TravelRuleNaturalPerson](docs/TravelRuleNaturalPerson.md)
 - [TravelRuleNaturalPersonNameIdentifier](docs/TravelRuleNaturalPersonNameIdentifier.md)
 - [TravelRuleOwnershipProof](docs/TravelRuleOwnershipProof.md)
 - [TravelRulePerson](docs/TravelRulePerson.md)
 - [TravelRulePiiIVMS](docs/TravelRulePiiIVMS.md)
 - [TravelRulePolicyRuleResponse](docs/TravelRulePolicyRuleResponse.md)
 - [TravelRulePrescreeningRule](docs/TravelRulePrescreeningRule.md)
 - [TravelRuleProvider](docs/TravelRuleProvider.md)
 - [TravelRuleResult](docs/TravelRuleResult.md)
 - [TravelRuleStatusEnum](docs/TravelRuleStatusEnum.md)
 - [TravelRuleTransactionBlockchainInfo](docs/TravelRuleTransactionBlockchainInfo.md)
 - [TravelRuleUpdateVASPDetails](docs/TravelRuleUpdateVASPDetails.md)
 - [TravelRuleVASP](docs/TravelRuleVASP.md)
 - [TravelRuleVASPExternalEntity](docs/TravelRuleVASPExternalEntity.md)
 - [TravelRuleVASPExternalEntityConfig](docs/TravelRuleVASPExternalEntityConfig.md)
 - [TravelRuleVASPExternalEntityRegistration](docs/TravelRuleVASPExternalEntityRegistration.md)
 - [TravelRuleValidateDateAndPlaceOfBirth](docs/TravelRuleValidateDateAndPlaceOfBirth.md)
 - [TravelRuleValidateFullTransactionRequest](docs/TravelRuleValidateFullTransactionRequest.md)
 - [TravelRuleValidateGeographicAddress](docs/TravelRuleValidateGeographicAddress.md)
 - [TravelRuleValidateLegalNameIdentifier](docs/TravelRuleValidateLegalNameIdentifier.md)
 - [TravelRuleValidateLegalPerson](docs/TravelRuleValidateLegalPerson.md)
 - [TravelRuleValidateLegalPersonNameIdentifier](docs/TravelRuleValidateLegalPersonNameIdentifier.md)
 - [TravelRuleValidateNationalIdentification](docs/TravelRuleValidateNationalIdentification.md)
 - [TravelRuleValidateNaturalNameIdentifier](docs/TravelRuleValidateNaturalNameIdentifier.md)
 - [TravelRuleValidateNaturalPerson](docs/TravelRuleValidateNaturalPerson.md)
 - [TravelRuleValidateNaturalPersonNameIdentifier](docs/TravelRuleValidateNaturalPersonNameIdentifier.md)
 - [TravelRuleValidatePerson](docs/TravelRuleValidatePerson.md)
 - [TravelRuleValidatePiiIVMS](docs/TravelRuleValidatePiiIVMS.md)
 - [TravelRuleValidateTransactionRequest](docs/TravelRuleValidateTransactionRequest.md)
 - [TravelRuleValidateTransactionResponse](docs/TravelRuleValidateTransactionResponse.md)
 - [TravelRuleVaspForVault](docs/TravelRuleVaspForVault.md)
 - [TravelRuleVerdictEnum](docs/TravelRuleVerdictEnum.md)
 - [TriggerOmnibusSweepRequest](docs/TriggerOmnibusSweepRequest.md)
 - [TriggerOmnibusSweepResponse](docs/TriggerOmnibusSweepResponse.md)
 - [TriggerRuleOutcomeEnum](docs/TriggerRuleOutcomeEnum.md)
 - [TriggerScreeningRequest](docs/TriggerScreeningRequest.md)
 - [TriggerScreeningResponse](docs/TriggerScreeningResponse.md)
 - [TriggerValidationFlowResponse](docs/TriggerValidationFlowResponse.md)
 - [TrustProofOfAddressCreateResponse](docs/TrustProofOfAddressCreateResponse.md)
 - [TrustProofOfAddressRequest](docs/TrustProofOfAddressRequest.md)
 - [TrustProofOfAddressResponse](docs/TrustProofOfAddressResponse.md)
 - [TxLog](docs/TxLog.md)
 - [TypedMessageTransactionStatusEnum](docs/TypedMessageTransactionStatusEnum.md)
 - [USWireAddress](docs/USWireAddress.md)
 - [USWireDestination](docs/USWireDestination.md)
 - [UnfreezeTransactionResponse](docs/UnfreezeTransactionResponse.md)
 - [UnmanagedWallet](docs/UnmanagedWallet.md)
 - [UnspentInput](docs/UnspentInput.md)
 - [UnspentInputsResponse](docs/UnspentInputsResponse.md)
 - [UnstakeRequest](docs/UnstakeRequest.md)
 - [UpdateAssetUserMetadataRequest](docs/UpdateAssetUserMetadataRequest.md)
 - [UpdateAutomationSettingsRequest](docs/UpdateAutomationSettingsRequest.md)
 - [UpdateBlockchainResponse](docs/UpdateBlockchainResponse.md)
 - [UpdateBulkTransferRequest](docs/UpdateBulkTransferRequest.md)
 - [UpdateCallbackHandlerRequest](docs/UpdateCallbackHandlerRequest.md)
 - [UpdateCallbackHandlerResponse](docs/UpdateCallbackHandlerResponse.md)
 - [UpdateConnectedAccountCredentialsRequest](docs/UpdateConnectedAccountCredentialsRequest.md)
 - [UpdateConnectedAccountCredentialsResponse](docs/UpdateConnectedAccountCredentialsResponse.md)
 - [UpdateCounterpartyGroupRequest](docs/UpdateCounterpartyGroupRequest.md)
 - [UpdateDraftRequest](docs/UpdateDraftRequest.md)
 - [UpdateFindingExternalRequest](docs/UpdateFindingExternalRequest.md)
 - [UpdateLegalEntityRequest](docs/UpdateLegalEntityRequest.md)
 - [UpdateOmnibusAddressDescriptionRequest](docs/UpdateOmnibusAddressDescriptionRequest.md)
 - [UpdateTagRequest](docs/UpdateTagRequest.md)
 - [UpdateTokenOwnershipStatusDto](docs/UpdateTokenOwnershipStatusDto.md)
 - [UpdateTransferRequestRequest](docs/UpdateTransferRequestRequest.md)
 - [UpdateTransferRequestResponse](docs/UpdateTransferRequestResponse.md)
 - [UpdateVaultAccountAssetAddressRequest](docs/UpdateVaultAccountAssetAddressRequest.md)
 - [UpdateVaultAccountRequest](docs/UpdateVaultAccountRequest.md)
 - [UpdateWebhookCustomHeadersRequest](docs/UpdateWebhookCustomHeadersRequest.md)
 - [UpdateWebhookMtlsConfigRequest](docs/UpdateWebhookMtlsConfigRequest.md)
 - [UpdateWebhookOauthRequest](docs/UpdateWebhookOauthRequest.md)
 - [UpdateWebhookRequest](docs/UpdateWebhookRequest.md)
 - [UpdateWorkflowStatusRequest](docs/UpdateWorkflowStatusRequest.md)
 - [UpdateWorkflowStatusResponse](docs/UpdateWorkflowStatusResponse.md)
 - [UpsertUtxoSelectionConfigRequest](docs/UpsertUtxoSelectionConfigRequest.md)
 - [UsWirePaymentInfo](docs/UsWirePaymentInfo.md)
 - [UsdValuation](docs/UsdValuation.md)
 - [UsdcGatewayWalletAsset](docs/UsdcGatewayWalletAsset.md)
 - [UsdcGatewayWalletInfoResponse](docs/UsdcGatewayWalletInfoResponse.md)
 - [UsdcGatewayWalletStatusResponse](docs/UsdcGatewayWalletStatusResponse.md)
 - [UserGroupCreateRequest](docs/UserGroupCreateRequest.md)
 - [UserGroupCreateResponse](docs/UserGroupCreateResponse.md)
 - [UserGroupResponse](docs/UserGroupResponse.md)
 - [UserGroupUpdateRequest](docs/UserGroupUpdateRequest.md)
 - [UserResponse](docs/UserResponse.md)
 - [UserRole](docs/UserRole.md)
 - [UserStatus](docs/UserStatus.md)
 - [UserType](docs/UserType.md)
 - [UtxoBoostErrorResponse](docs/UtxoBoostErrorResponse.md)
 - [UtxoBoostErrorResponseOneOf](docs/UtxoBoostErrorResponseOneOf.md)
 - [UtxoBoostTransactionRequest](docs/UtxoBoostTransactionRequest.md)
 - [UtxoBoostTransactionResponse](docs/UtxoBoostTransactionResponse.md)
 - [UtxoIdentifier](docs/UtxoIdentifier.md)
 - [UtxoInput](docs/UtxoInput.md)
 - [UtxoInput2](docs/UtxoInput2.md)
 - [UtxoInputSelection](docs/UtxoInputSelection.md)
 - [UtxoLabelFailure](docs/UtxoLabelFailure.md)
 - [UtxoLabelsErrorResponse](docs/UtxoLabelsErrorResponse.md)
 - [UtxoOutput](docs/UtxoOutput.md)
 - [UtxoSelectionConfigEntry](docs/UtxoSelectionConfigEntry.md)
 - [UtxoSelectionConfigResponse](docs/UtxoSelectionConfigResponse.md)
 - [UtxoSelectionConfigSourceEnum](docs/UtxoSelectionConfigSourceEnum.md)
 - [UtxoSelectionFilters](docs/UtxoSelectionFilters.md)
 - [UtxoSelectionParams](docs/UtxoSelectionParams.md)
 - [UtxoSelectionStrategyEnum](docs/UtxoSelectionStrategyEnum.md)
 - [ValidateAddressResponse](docs/ValidateAddressResponse.md)
 - [ValidateBulkTransferRequest](docs/ValidateBulkTransferRequest.md)
 - [ValidateLayerZeroChannelResponse](docs/ValidateLayerZeroChannelResponse.md)
 - [ValidationKeyDto](docs/ValidationKeyDto.md)
 - [Validator](docs/Validator.md)
 - [VaultAccount](docs/VaultAccount.md)
 - [VaultAccountTagAttachmentOperation](docs/VaultAccountTagAttachmentOperation.md)
 - [VaultAccountTagAttachmentPendingOperation](docs/VaultAccountTagAttachmentPendingOperation.md)
 - [VaultAccountTagAttachmentRejectedOperation](docs/VaultAccountTagAttachmentRejectedOperation.md)
 - [VaultAccountsFilters](docs/VaultAccountsFilters.md)
 - [VaultAccountsPagedResponse](docs/VaultAccountsPagedResponse.md)
 - [VaultAccountsPagedResponsePaging](docs/VaultAccountsPagedResponsePaging.md)
 - [VaultAccountsTagAttachmentOperationsRequest](docs/VaultAccountsTagAttachmentOperationsRequest.md)
 - [VaultAccountsTagAttachmentOperationsResponse](docs/VaultAccountsTagAttachmentOperationsResponse.md)
 - [VaultActionStatus](docs/VaultActionStatus.md)
 - [VaultAsset](docs/VaultAsset.md)
 - [VaultWalletAddress](docs/VaultWalletAddress.md)
 - [VendorDto](docs/VendorDto.md)
 - [VerdictConfig](docs/VerdictConfig.md)
 - [VersionSummary](docs/VersionSummary.md)
 - [WalletAsset](docs/WalletAsset.md)
 - [WalletAssetAdditionalInfo](docs/WalletAssetAdditionalInfo.md)
 - [Webhook](docs/Webhook.md)
 - [WebhookCustomHeadersSet](docs/WebhookCustomHeadersSet.md)
 - [WebhookEvent](docs/WebhookEvent.md)
 - [WebhookMetric](docs/WebhookMetric.md)
 - [WebhookMtlsConfig](docs/WebhookMtlsConfig.md)
 - [WebhookMtlsCsrResponse](docs/WebhookMtlsCsrResponse.md)
 - [WebhookMtlsKeyAlgorithm](docs/WebhookMtlsKeyAlgorithm.md)
 - [WebhookOauthCredentials](docs/WebhookOauthCredentials.md)
 - [WebhookOauthSigningAlg](docs/WebhookOauthSigningAlg.md)
 - [WebhookPaginatedResponse](docs/WebhookPaginatedResponse.md)
 - [WithdrawRequest](docs/WithdrawRequest.md)
 - [WorkflowConfigStatus](docs/WorkflowConfigStatus.md)
 - [WorkflowConfigurationId](docs/WorkflowConfigurationId.md)
 - [WorkflowExecutionOperation](docs/WorkflowExecutionOperation.md)
 - [WorkflowStatusEnum](docs/WorkflowStatusEnum.md)
 - [Workspace](docs/Workspace.md)
 - [WriteAbiFunction](docs/WriteAbiFunction.md)
 - [WriteCallFunctionDto](docs/WriteCallFunctionDto.md)
 - [WriteCallFunctionDtoAbiFunction](docs/WriteCallFunctionDtoAbiFunction.md)
 - [WriteCallFunctionResponseDto](docs/WriteCallFunctionResponseDto.md)


<a id="documentation-for-authorization"></a>
## Documentation For Authorization


Authentication schemes defined for the API:
<a id="bearerTokenAuth"></a>
### bearerTokenAuth

- **Type**: Bearer authentication (JWT)

<a id="ApiKeyAuth"></a>
### ApiKeyAuth

- **Type**: API key
- **API key parameter name**: X-API-Key
- **Location**: HTTP header


## Author

developers@fireblocks.com


## Request headers

Header names are case-insensitive: `accept` and `Accept` are the same header, and only one is sent.
The `_headers` dict you pass to an API method is copied, so the SDK never modifies it.
