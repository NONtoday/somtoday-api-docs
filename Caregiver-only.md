### Caregiver only

Only works on caregiver accounts.

### Caregivers (only works on caregiver accounts) `GET /rest/v1/verzorgers`
<details><summary>Click to open</summary>

#### Parameters

| Name          | Type     | Value                    |
|---------------|----------|--------------------------|
| Authorization | Header   | Bearer [access_token]    |

#### Returns
```json
{
  "items": [
    {
      "$type": "verzorger.RVerzorger",
      "links": [
        {
          "id": 1234567890123,
          "rel": "self",
          "type": "verzorger.RVerzorger",
          "href": "https://api.somtoday.nl/rest/v1/verzorgers/1234567890123"
        }
      ],
      "permissions": [
        {
          "full": "verzorger.RVerzorger:READ:INSTANCE(1234567890123)",
          "type": "verzorger.RVerzorger",
          "operations": [
            "READ"
          ],
          "instances": [
            "INSTANCE(1234567890123)"
          ]
        }
      ],
      "additionalObjects": {},
      "voorletters": "J.",
      "achternaam": "Modaal",
      "mobielNummer": "06-12345678",
      "email": "yourcaregiver@gmail.com",
      "adres": {
        "$type": "adres.RAdres",
        "links": [
          {
            "id": 1234567890123,
            "rel": "koppeling",
            "type": "adres.RAdres"
          }
        ],
        "permissions": [],
        "additionalObjects": {},
        "straat": "Voorbeeldstraat",
        "huisnummer": "99",
        "plaatsnaam": "LUILEKKERLAND",
        "postcode": "1234AB",
        "telefoonnummer": "020-1234567",
        "isBuitenlandsAdres": false,
        "land": "Nederland"
      },
      "geslacht": "MAN"
    }
  ]
}
```

</details>

### Get parent evening `GET /rest/v1/ouderavond/[id]`
<details><summary>Click to open</summary>

Fetches the current state of a parent-teacher evening ("ouderavond"): the subjects/teachers available, the time slots, and which meeting requests have already been made. `[id]` is the ouderavond id, which you'll have from wherever the list of ouderavonden is fetched.

#### Parameters

| Name          | Type   | Value                  |
|---------------|--------|------------------------|
| id            | URL    | [ouderavond id]        |
| Authorization | Header | Bearer [access_token]  |

#### Returns
```json
{
  "$type": "ouderavond.ROuderavondData",
  "ouderavond": {
    "links": [
      {
        "id": 1234567890123,
        "rel": "self",
        "type": "ouderavond.ROuderavond",
        "href": "https://api.somtoday.nl/rest/v1/ouderavond/1234567890123"
      }
    ],
    "permissions": [
      {
        "full": "ouderavond.ROuderavond:READ,UPDATE,DELETE:INSTANCE(1234567890123)",
        "type": "ouderavond.ROuderavond",
        "operations": ["READ", "UPDATE", "DELETE"],
        "instances": ["INSTANCE(1234567890123)"]
      }
    ],
    "additionalObjects": {},
    "aanvragenTot": "2026-11-18",
    "maxAantalGesprekken": 2,
    "naam": "REDACTED",
    "verwijderdUitZermelo": false,
    "opmerkingDocentToegestaan": false,
    "extraLangGesprekToegestaan": false
  },
  "leerling": {
    "links": [
      {
        "id": 1234567890123,
        "rel": "self",
        "type": "leerling.RLeerlingPrimer",
        "href": "https://api.somtoday.nl/rest/v1/leerlingen/1234567890123"
      }
    ],
    "permissions": [
      {
        "full": "leerling.RLeerlingPrimer:READ,UPDATE,DELETE:INSTANCE(1234567890123)",
        "type": "leerling.RLeerlingPrimer",
        "operations": ["READ", "UPDATE", "DELETE"],
        "instances": ["INSTANCE(1234567890123)"]
      }
    ],
    "additionalObjects": {},
    "UUID": "00000000-0000-0000-0000-000000000000",
    "leerlingnummer": 402638,
    "roepnaam": "Lenn",
    "achternaam": "Steenbergen",
    "pasfotoUrl": "https://api.somtoday.nl/rest/v1/pasfoto/0792a6e2-9833-45e8-b1eb-1498cf22f10d/AbC123dEf256gHi7890AbC123dEf256g"
  },
  "keuzesHash": 237796632,
  "afspraakVerzoeken": [
    {
      "$type": "ouderavond.ROuderavondAfspraakVerzoek",
      "id": 441631,
      "titel": "Nederlandse taal en literatuur (netl)",
      "aangevraagd": false,
      "extraGesprekstijd": false,
      "vak": "Nederlandse taal en literatuur",
      "docenten": ["Mevr. G. REDACTED"]
    },
    {
      "$type": "ouderavond.ROuderavondAfspraakVerzoek",
      "id": 441649,
      "titel": "Duits (dutl)",
      "aangevraagd": false,
      "extraGesprekstijd": false,
      "vak": "Duitse taal en literatuur",
      "docenten": ["Mevr. M. de REDACTED"]
    },
    ...
  ],
  "inschrijfStatus": "GEEN_GESPREK",
  "isOpmerkingVoorRoostermakerToegestaan": false,
  "heeftMeerdereLeerlingUitnodigingenVoorDezeOuderavond": false,
  "laatsteReactie": "2026-11-17T17:54:49",
  "heeftAfspraak": false,
  "dagen": [
    {
      "$type": "ouderavond.ROuderavondDag",
      "datum": "2026-11-19",
      "zermeloId": 3752
    }
  ],
  "voorkeurssloten": []
}
```

</details>

### Submit parent evening choices `POST /rest/v1/ouderavond/[id]`
<details><summary>Click to open</summary>

Same URL as the GET above. Submits which meeting requests the caregiver wants (and any own unavailability), for the ouderavond with id `[id]`. `keuzesHash` should be the value from the most recent GET, presumably it's used to detect whether the available slots changed in the meantime.

#### Parameters

| Name          | Type   | Value                  |
|---------------|--------|------------------------|
| id            | URL    | [ouderavond id]        |
| Authorization | Header | Bearer [access_token]  |

#### Body
```json
{
  "$type": "ouderavond.ROuderavondKeuzeInput",
  "verzoeken": [
    {
      "$type": "ouderavond.ROuderavondAfspraakVerzoekInput",
      "id": 441631,
      "aangevraagd": false,
      "extraGesprekstijd": false
    },
    {
      "$type": "ouderavond.ROuderavondAfspraakVerzoekInput",
      "id": 441649,
      "aangevraagd": false,
      "extraGesprekstijd": false
    },
    ...
  ],
  "verzorgerAfwezigheden": [],
  "keuzesHash": 237796632
}
```

`verzoeken` is the full list of `afspraakVerzoeken` ids from the GET response, each with `aangevraagd` set to `true` for the ones you want a meeting for.

#### Returns

The updated `ouderavond.ROuderavondData` object same shape as the GET response above, reflecting the new `aangevraagd` values and `inschrijfStatus`.

</details>
