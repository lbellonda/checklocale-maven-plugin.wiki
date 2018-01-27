The following parameters can be configured:

### Required Parameters

| Name | Type | Description |
| --- | --- | --- |
| **directories** | String[] | Folders to check |

### Optional Parameters

| Name | Type | Description |
| --- | --- | --- |
|**baseLocale** | String | The locale code for the locale to be taken as the base one (default: none). |
|**encoding** | String | Encoding of the properties (default: UTF-8). |
|**errors** | boolean | Flag to fire errors, if false only warnings will be issued (default false). |
|**fileNameContainsLocaleCode** | boolean | Flag to declare that the localization file contains |the code if the flag is false (the default) the files names are: strings.properties if the flag is true, the |file names will be: strings_en_US.properties, strings_it_IT.properties (default: false). |
|**outputFolder** | String | The output folder where the normalized data will be written it is a subfolder of the target folder (default: checklocale). |
|**preventOutput** | boolean | Flag to avoid output, if true no output will be generated (default: false). |
|**strict** | boolean | Flag to allow only canonical format using '#' as separator (default: false). |
