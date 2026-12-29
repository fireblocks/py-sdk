# CosignerVersionInstaller

Installer of this version, or `null` if there is none (`SANDBOX` and `PLAIN` cosigners, no installer published, or it could not be retrieved).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Signed download link of the installer of this version. It is a secret, so do not share or log it. | 
**url_expires_at** | **datetime** | When the download link stops working (ISO 8601, UTC). This is about the link only, not about how long the version is supported. | 

## Example

```python
from fireblocks.models.cosigner_version_installer import CosignerVersionInstaller

# TODO update the JSON string below
json = "{}"
# create an instance of CosignerVersionInstaller from a JSON string
cosigner_version_installer_instance = CosignerVersionInstaller.from_json(json)
# print the JSON string representation of the object
print(CosignerVersionInstaller.to_json())

# convert the object into a dict
cosigner_version_installer_dict = cosigner_version_installer_instance.to_dict()
# create an instance of CosignerVersionInstaller from a dict
cosigner_version_installer_from_dict = CosignerVersionInstaller.from_dict(cosigner_version_installer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


