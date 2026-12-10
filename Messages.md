## Messages

### Message recipients `GET /rest/v1/medewerkers/ontvangers`
<details><summary>Click to open</summary>

Fetches the possible recipients (staff members) for a new message.

#### Parameters

| Name          | Type      | Value                    |
|---------------|-----------|--------------------------|
| Authorization | Header    | Bearer [access_token]    |
| additional    | Parameter | vakkenDocentVoorLeerling |

#### Returns
```json
{
  "items": [
    {
      "$type": "medewerker.RMedewerker",
      "links": [
        {
          "id": 1234,
          "rel": "self",
          "type": "medewerker.RMedewerker",
          "href": "https://api.somtoday.nl/rest/v1/medewerkers/1234"
        }
      ],
      "additionalObjects": {
        "vakkenDocentVoorLeerling": {
          "$type": "LinkableWrapper",
          "items": [
            {
              "$type": "onderwijsinrichting.RVak",
              "links": [
                {
                  "id": 1234,
                  "rel": "self",
                  "type": "onderwijsinrichting.RVak",
                  "href": "https://api.somtoday.nl/rest/v1/vakken/1234"
                }
              ],
              "afkorting": "dutl",
              "naam": "Duitse taal en literatuur",
              "UUID": "00000000-0000-0000-0000-000000000000"
            },
            ...
          ]
        }
      },
      "UUID": "00000000-0000-0000-0000-000000000000",
      "nummer": 308382,
      "afkorting": "vrim",
      "achternaam": "REDACTED",
      "geslacht": "VROUW",
      "voorvoegsel": "de",
      "voorletters": "M.",
      "roepnaam": "REDACTED"
    },
    ...
  ]
}
```

</details>

### Messages (conversations) `GET /rest/v1/boodschappen/conversaties`
<details><summary>Click to open</summary>

Fetches your SomToday messages/berichten.

#### Parameters

| Name          | Type      | Value                  |
|---------------|-----------|------------------------|
| Authorization | Header    | Bearer [access_token]  |
| additional    | Parameter | verzondenDoorGebruiker |
| additional    | Parameter | verzenderCorrespondent |
| additional    | Parameter | aantalExtraOntvangers  |
| additional    | Parameter | actiefVoorGebruiker    |
| alle          | Parameter | true/false             |

#### Returns
```json
{
    "items":[
        {
            "$type":"berichten.RBoodschapConversatie",
            "boodschappen":[
                {
                    "links":[
                        {
                            "id":1234567890,
                            "rel":"koppeling",
                            "type":"berichten.RBoodschap"
                        }
                    ],
            "permissions":[],
            "additionalObjects":{
                "aantalExtraOntvangers":0,
                "verzondenDoorGebruiker":false,
                "ontvangerCorrespondenten":{
                    "$type":"NonLinkableWrapper",
                    "items":[
                        {
                            "$type":"berichten.RBoodschapCorrespondent",
                            "naam":"REDACTED",
                            "vakken":[]
                        },
                            {
                                "$type":"berichten.RBoodschapCorrespondent",
                                "naam":"REDACTED",
                                "vakken":[]
                                }
                    ]             
                },
                    "verzenderCorrespondent":{
                        "$type":"berichten.RBoodschapCorrespondent",
                        "naam":"REDACTED",
                        "sorteerNaam":"REDACTED",
                        "initialen":"REDACTED",
                        "vakken":[
                            {
                                "links":[
                                    {
                                        "id":1234567890,
                                        "rel":"self",
                                        "type":"onderwijsinrichting.RVak",
                                        "href":"https://api.somtoday.nl/rest/v1/vakken/1234567890"
                                        }
                                    ],
                                    "permissions":[
                                        {
                                            "full":"onderwijsinrichting.RVak:READ,UPDATE,DELETE:INSTANCE(1234567890)",
                                            "type":"onderwijsinrichting.RVak",
                                            "operations":["READ","UPDATE","DELETE"],
                                            "instances":["INSTANCE(1234567890)"]
                                        }
                                    ],
                                    "additionalObjects":{},
                                    "afkorting":"schk",
                                    "naam":"scheikunde",
                                    "UUID":"UUID"
                            }
                        ]
                    },
                    "actiefVoorGebruiker":true,
                    "isOuderavondUitnodiging":false
            },
            "startPublicatie":"tijd",
            "verzendDatum":"tijd",
            "wijzigingsDatum":"tijd",
            "draft":false,
            "onderwerp":"REDACTED",
            "inhoud":"REDACTED",
            "prioriteit":"NORMAAL",
            "notificatieType":"Bericht",
            "bijlages":[
                {
                    "links":[
                        {
                            "id":1234567890,
                            "rel":"koppeling",
                            "type":"berichten.RBoodschapBijlage"
                        }
                    ],
                    "permissions":[],
                    "additionalObjects":{},
                    "assemblyResults":[
                        {
                            "links":[
                                {
                                    "id":1234567890,
                                    "rel":"koppeling",
                                    "type":"cloudfiles.bestanden.RAssemblyResult"
                                }
                            ],
                            "permissions":[],
                            "additionalObjects":{},
                            "assemblyFileType":"MISC",
                            "fileExtension":"xlsx",
                            "mimeType":"application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                            "fileSize":11039,
                            "fileType":"office",
                            "fileUrl":"REDACTED.xlsx",
                            "sslUrl":"REDACTED.xlsx",
                            "fileName":"REDACTED.xlsx"
                        }
                    ],
                    "sortering":0
                }
            ]
                }
            ]
        },
        ...
    ]
}
```
</details>

### Send a new message (start conversation) `POST /rest/v1/verstuurdbericht/nieuw?alsConversatieBoodschap=true`
<details><summary>Click to open</summary>

Starts a new conversation with a staff member. `alsConversatieBoodschap=true` creates it as a conversation message rather than a one-off notification. The recipient id (`ontvangers[].links[0].id`) comes from `GET /rest/v1/medewerkers/ontvangers`.

#### Parameters

| Name                     | Type      | Value                 |
|--------------------------|-----------|-----------------------|
| Authorization            | Header    | Bearer [access_token] |
| alsConversatieBoodschap  | Parameter | true/false            |

#### Body
```json
{
  "onderwerp": "REDACTED",
  "inhoud": "REDACTED",
  "ontvangers": [
    {
      "links": [
        {
          "id": 1234567890123,
          "rel": "self",
          "type": "medewerker.RMedewerkerPrimer"
        }
      ]
    }
  ]
}
```

#### Returns
```json
{
  "links": [
    {
      "id": 1234567890123,
      "rel": "koppeling",
      "type": "berichten.RBoodschap"
    }
  ],
  "permissions": [],
  "additionalObjects": {
    "aantalExtraOntvangers": 0,
    "verzondenDoorGebruiker": true,
    "ontvangerCorrespondenten": {
      "$type": "wrappers.NonLinkableWrapper",
      "items": [
        {
          "$type": "berichten.RBoodschapCorrespondent",
          "naam": "Mevr. M. de REDACTED",
          "sorteerNaam": "REDACTED",
          "initialen": "MV",
          "vakken": [
            {
              "links": [
                {
                  "id": 1234567890123,
                  "rel": "self",
                  "type": "onderwijsinrichting.RVak",
                  "href": "https://api.somtoday.nl/rest/v1/vakken/1234567890123"
                }
              ],
              "permissions": [
                {
                  "full": "onderwijsinrichting.RVak:READ,UPDATE,DELETE:INSTANCE(1234567890123)",
                  "type": "onderwijsinrichting.RVak",
                  "operations": ["READ", "UPDATE", "DELETE"],
                  "instances": ["INSTANCE(1234567890123)"]
                }
              ],
              "additionalObjects": {},
              "afkorting": "ml",
              "naam": "mentorles",
              "UUID": "00000000-0000-0000-0000-000000000000"
            },
            {
              "links": [
                {
                  "id": 1234567890124,
                  "rel": "self",
                  "type": "onderwijsinrichting.RVak",
                  "href": "https://api.somtoday.nl/rest/v1/vakken/1234567890124"
                }
              ],
              "permissions": [
                {
                  "full": "onderwijsinrichting.RVak:READ,UPDATE,DELETE:INSTANCE(1234567890124)",
                  "type": "onderwijsinrichting.RVak",
                  "operations": ["READ", "UPDATE", "DELETE"],
                  "instances": ["INSTANCE(1234567890124)"]
                }
              ],
              "additionalObjects": {},
              "afkorting": "dutl",
              "naam": "Duitse taal en literatuur",
              "UUID": "00000000-0000-0000-0000-000000000000"
            }
          ]
        }
      ]
    },
    "verzenderCorrespondent": {
      "$type": "berichten.RBoodschapCorrespondent",
      "naam": "Lenn Steenbergen",
      "sorteerNaam": "SteenbergenLenn",
      "initialen": "LS",
      "vakken": []
    },
    "actiefVoorGebruiker": null,
    "isOuderavondUitnodiging": false
  },
  "startPublicatie": "2026-12-10T12:29:40.397920941+01:00",
  "verzendDatum": "2026-12-10T12:29:40.397+01:00",
  "draft": false,
  "onderwerp": "REDACTED",
  "inhoud": "REDACTED",
  "prioriteit": "NORMAAL",
  "notificatieType": "Bericht",
  "bijlages": []
}
```

</details>

### Reply to a message `POST /rest/v1/verstuurdbericht/reactie?alsConversatieBoodschap=true`
<details><summary>Click to open</summary>

Sends a reply within an existing conversation. `alsConversatieBoodschap=true` keeps the reply threaded under the original message instead of creating a new standalone message. The id to reply to (`reactieOp.links[0].id`) can be gotten from a `berichten.RBoodschap` returned by `GET /rest/v1/boodschappen/conversaties`.

#### Parameters

| Name                     | Type      | Value                 |
|--------------------------|-----------|-----------------------|
| Authorization            | Header    | Bearer [access_token] |
| alsConversatieBoodschap  | Parameter | true/false            |

#### Body
```json
{
  "inhoud": "REDACTED",
  "reactieOp": {
    "links": [
      {
        "id": 1234567890123,
        "rel": "self",
        "type": "berichten.RBoodschap"
      }
    ]
  }
}
```

#### Returns
```json
{
  "links": [
    {
      "id": 1234567890123,
      "rel": "koppeling",
      "type": "berichten.RBoodschap"
    }
  ],
  "permissions": [],
  "additionalObjects": {
    "aantalExtraOntvangers": 0,
    "verzondenDoorGebruiker": true,
    "ontvangerCorrespondenten": {
      "$type": "wrappers.NonLinkableWrapper",
      "items": [
        {
          "$type": "berichten.RBoodschapCorrespondent",
          "naam": "Mevr. M. de REDACTED",
          "sorteerNaam": "REDACTED",
          "initialen": "MV",
          "vakken": [
            {
              "links": [
                {
                  "id": 1234567890123,
                  "rel": "self",
                  "type": "onderwijsinrichting.RVak",
                  "href": "https://api.somtoday.nl/rest/v1/vakken/1234567890123"
                }
              ],
              "permissions": [
                {
                  "full": "onderwijsinrichting.RVak:READ,UPDATE,DELETE:INSTANCE(1234567890123)",
                  "type": "onderwijsinrichting.RVak",
                  "operations": ["READ", "UPDATE", "DELETE"],
                  "instances": ["INSTANCE(1234567890123)"]
                }
              ],
              "additionalObjects": {},
              "afkorting": "dutl",
              "naam": "Duitse taal en literatuur",
              "UUID": "00000000-0000-0000-0000-000000000000"
            }
          ]
        }
      ]
    },
    "verzenderCorrespondent": {
      "$type": "berichten.RBoodschapCorrespondent",
      "naam": "Lenn Steenbergen",
      "sorteerNaam": "SteenbergenLenn",
      "initialen": "LS",
      "vakken": []
    },
    "actiefVoorGebruiker": null,
    "isOuderavondUitnodiging": false
  },
  "startPublicatie": "2026-11-17T19:26:57.635657723+01:00",
  "verzendDatum": "2026-11-17T19:26:57.635+01:00",
  "draft": false,
  "onderwerp": "REDACTED",
  "inhoud": "REDACTED",
  "prioriteit": "NORMAAL",
  "notificatieType": "Bericht",
  "bijlages": []
}
```

</details>

