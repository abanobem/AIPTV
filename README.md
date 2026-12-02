Upload the contents of this folder to the root of your public GitHub repository.

Channel DRM object examples:
- ClearKey: `{"enabled":true,"type":"clearkey","clearkeys":{"KEY_ID_HEX":"CONTENT_KEY_HEX"}}`
- Widevine: `{"enabled":true,"type":"widevine","license_url":"https://license.example/"}`
- PlayReady: `{"enabled":true,"type":"playready","license_url":"https://license.example/"}`

Only use authorized keys/license services. Do not publish confidential tokens or private credentials.
