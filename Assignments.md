## Assignments

Submitting ("inleveren") homework that has a submission period (`inleverperiodes: true` on a `studiewijzer.RStudiewijzerItem`) is a multi-step flow: register the file, upload its bytes to Google Cloud Storage, then tell Somtoday the upload is done.

### Get submission details `GET /rest/v1/studiewijzeritemdagtoekenningen/inleverdetails/[id]`
<details><summary>Click to open</summary>

Fetches the current submissions (if any) for a homework-from-days assignment, plus the conversation thread Somtoday keeps alongside submissions. `[id]` is the `studiewijzeritemdagtoekenningen` id (the assignment instance assigned to you, from `GET /rest/v1/studiewijzeritemdagtoekenningen`).

#### Parameters

| Name          | Type   | Value                  |
|---------------|--------|------------------------|
| id            | URL    | [assignment id]        |
| Authorization | Header | Bearer [access_token]  |

#### Returns, before anything has been submitted
```json
{
  "$type": "berichten.RLeerlingInleveringDetails",
  "inleveringen": [],
  "aantalInleveringenInVerwerking": 0,
  "conversatie": {
    "$type": "berichten.RBoodschapConversatie",
    "boodschappen": []
  }
}
```

#### Returns, after a submission exists

`inleveringen` gets one entry per submission, each describing the assignment (`inleveropdracht`) and the uploaded file (`bestand`); `conversatie` picks up the automatic "X is ingeleverd" notification.

```json
{
  "$type": "berichten.RLeerlingInleveringDetails",
  "inleveringen": [
    {
      "links": [
        {
          "id": 1234567890123,
          "rel": "koppeling",
          "type": "berichten.RInlevering"
        }
      ],
      "permissions": [],
      "additionalObjects": {
        "inleveropdracht": {
          "$type": "studiewijzer.RSWIDagToekenning",
          "links": [
            {
              "id": 1234567890123,
              "rel": "self",
              "type": "studiewijzer.RSWIDagToekenning",
              "href": "https://api.somtoday.nl/rest/v1/studiewijzeritemdagtoekenningen/1234567890123"
            }
          ],
          "permissions": [
            {
              "full": "studiewijzer.RSWIDagToekenning:READ,UPDATE,DELETE:INSTANCE(1234567890123)",
              "type": "studiewijzer.RSWIDagToekenning",
              "operations": ["READ", "UPDATE", "DELETE"],
              "instances": ["INSTANCE(1234567890123)"]
            }
          ],
          "additionalObjects": {},
          "studiewijzerItem": {
            "links": [
              {
                "id": 1234567890123,
                "rel": "self",
                "type": "studiewijzer.RStudiewijzerItem",
                "href": "https://api.somtoday.nl/rest/v1/studiewijzeritems/1234567890123"
              }
            ],
            "permissions": [],
            "additionalObjects": {},
            "onderwerp": "REDACTED",
            "huiswerkType": "HUISWERK",
            "omschrijving": "<p>REDACTED</p>",
            "inleverperiodes": true,
            "lesmateriaal": false,
            "projectgroepen": false,
            "bijlagen": [
              {
                "links": [{ "id": 1234567890123, "rel": "koppeling", "type": "studiewijzer.RSWIBijlage" }],
                "permissions": [],
                "additionalObjects": {},
                "omschrijving": "REDACTED.docx",
                "bestand": {
                  "links": [{ "id": 1234567890123, "rel": "koppeling", "type": "bestanden.RBestand" }],
                  "permissions": [],
                  "additionalObjects": {},
                  "bestanddataId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.docx",
                  "bestandsnaam": "REDACTED.docx",
                  "bestandsgrootte": 26764
                },
                "sortering": 0,
                "zichtbaarVoorLeerling": true
              }
            ],
            "externeMaterialen": [],
            "inlevermomenten": [
              {
                "links": [{ "id": 1234567890123, "rel": "koppeling", "type": "studiewijzer.RInleverperiode" }],
                "permissions": [],
                "additionalObjects": {},
                "omschrijving": "REDACTED",
                "startGeldigheid": "2026-11-23T09:00:00.000+01:00",
                "eindGeldigheid": "2027-01-15T23:00:00.000+01:00",
                "plagiaatDetectie": false,
                "stuurBerichtBijInlevering": false,
                "inleveringenAantal": 0,
                "inleveringenVerwacht": 0,
                "startSortering": 0,
                "eindSortering": 0
              }
            ],
            "tonen": true,
            "notitieZichtbaarVoorLeerling": false,
            "tijdsindicatie": "90 minuten",
            "leerdoelen": ""
          },
          "sortering": 0,
          "synchroniseertMet": "REDACTED",
          "synchroniseertMetId": 1234567890123,
          "datumTijd": "2027-01-15T23:00:00.000+01:00",
          "lesgroep": { "...": "a lesgroep.RLesgroep object, see Homework.md" }
        },
        "GROEP_INLEVERAAR": null
      },
      "startPublicatie": "2026-12-05T11:46:37.55785+01:00",
      "verzendDatum": "2026-12-05T11:46:37.000+01:00",
      "wijzigingsDatum": "2026-12-05T11:46:37.557+01:00",
      "draft": false,
      "onderwerp": "Inlevering voor REDACTED",
      "mimeType": "",
      "inhoud": "REDACTED is ingeleverd.",
      "prioriteit": "NORMAAL",
      "notificatieType": "Inlevering",
      "bijlages": [],
      "bestand": {
        "links": [{ "id": 1234567890123, "rel": "koppeling", "type": "bestanden.RBestand" }],
        "permissions": [],
        "additionalObjects": {},
        "bestanddataId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.docx",
        "bestandsnaam": "REDACTED.docx",
        "bestandsgrootte": 5020
      },
      "status": "TE_BEOORDELEN"
    }
  ],
  "aantalInleveringenInVerwerking": 0,
  "conversatie": {
    "$type": "berichten.RBoodschapConversatie",
    "boodschappen": [
      {
        "links": [{ "id": 1234567890123, "rel": "koppeling", "type": "berichten.RBoodschap" }],
        "permissions": [],
        "additionalObjects": {
          "aantalExtraOntvangers": 0,
          "verzondenDoorGebruiker": false,
          "ontvangerCorrespondenten": {
            "$type": "wrappers.NonLinkableWrapper",
            "items": [
              {
                "$type": "berichten.RBoodschapCorrespondent",
                "naam": "Lenn Steenbergen",
                "sorteerNaam": "SteenbergenLenn",
                "initialen": "LS",
                "vakken": []
              }
            ]
          },
          "actiefVoorGebruiker": true,
          "isOuderavondUitnodiging": false
        },
        "startPublicatie": "2026-12-05T11:46:37.561759+01:00",
        "verzendDatum": "2026-12-05T11:46:37.000+01:00",
        "wijzigingsDatum": "2026-12-05T11:46:37.561+01:00",
        "draft": false,
        "onderwerp": "RE: REDACTED",
        "inhoud": "REDACTED.docx is ingeleverd.",
        "prioriteit": "NORMAAL",
        "notificatieType": "Bericht",
        "bijlages": []
      }
    ]
  }
}
```

`status` seen so far: `TE_BEOORDELEN` and `AKKOORD`.

</details>

### Step 1 — register the file `POST /rest/v1/gcs/upload`
<details><summary>Click to open</summary>

Tells Somtoday you're about to upload a file, and gets back a `bestandId` plus a short-lived, pre-signed Google Cloud Storage URL to upload the actual bytes to.

#### Parameters

| Name          | Type   | Value                  |
|---------------|--------|------------------------|
| Authorization | Header | Bearer [access_token]  |

#### Body
```json
{
  "filename": "REDACTED.docx",
  "fileSize": 5020,
  "mimeType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
  "extension": "docx"
}
```

#### Returns
```json
{
  "bestandId": 1234567890123,
  "url": "https://storage.googleapis.com/filetoday-prod-processed/[tenant-uuid]/[bestand-uuid].docx?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=[redacted]&X-Goog-Date=[timestamp]&X-Goog-Expires=900&X-Goog-SignedHeaders=content-type%3Bhost%3Bx-goog-content-length-range&X-Goog-Signature=[redacted]"
}
```

`url` expires after `X-Goog-Expires` seconds (900 in this example, i.e. 15 minutes).

</details>

### Step 2 — upload the file `PUT [the url from step 1]`
<details><summary>Click to open</summary>

A plain, pre-authenticated PUT straight to Google Cloud Storage — not a Somtoday endpoint, so no `Authorization` header or Somtoday-shaped body. The URL already carries everything GCS needs.

#### Parameters

| Name                         | Type   | Value                                      |
|------------------------------|--------|---------------------------------------------|
| x-goog-content-length-range | Header | `[fileSize],[fileSize]` (exact byte count)  |
| Content-Type                | Header | the file's mime type, matching step 1       |
| ngsw-bypass                  | Header | `true` (bypasses the app's service worker)  |

#### Body

The raw file bytes.

#### Returns

`200 OK` with an empty body on success. Response headers include `x-goog-generation`, `x-goog-hash` (crc32c/md5 of what was stored), and `x-goog-stored-content-length` for verifying the upload.

</details>

### Step 3 — finalize the submission `POST /rest/v1/studiewijzeritemdagtoekenningen/[id]/inleveren`
<details><summary>Click to open</summary>

Tells Somtoday the file(s) uploaded in step 2 are the submission for this assignment. `[id]` is the same `studiewijzeritemdagtoekenningen` id used for `inleverdetails` above.

#### Parameters

| Name          | Type   | Value                  |
|---------------|--------|------------------------|
| id            | URL    | [assignment id]        |
| Authorization | Header | Bearer [access_token]  |

#### Body
```json
{
  "bestandIds": [1234567890123],
  "urls": []
}
```

`bestandIds` takes the `bestandId`(s) from step 1 — multiple files can be submitted at once by uploading each one through steps 1–2 first and listing every `bestandId` here. `urls` appears to be an alternate way to submit externally-hosted links instead of uploaded files (unconfirmed — not exercised in this capture).

#### Returns

`200 OK` with an empty body. After this, `GET .../inleverdetails/[id]` shows the new submission (see above), with `status: "TE_BEOORDELEN"`.

</details>

### List assignments with a submission period `GET /rest/v1/studiewijzeritemdagtoekenningen`
<details><summary>Click to open</summary>

The same endpoint documented in Homework.md, filtered down to assignments that have a submission period and include each one's submission status. Handy for building a "to hand in" overview.

#### Parameters

| Name                                              | Type      | Value                              |
|----------------------------------------------------|-----------|-------------------------------------|
| geenDifferentiatieOfGedifferentieerdVoorLeerling   | Parameter | [student id]                       |
| studiewijzerItem.heeftInleverperiode               | Parameter | true                                |
| additional                                          | Parameter | leerlingen                          |
| additional                                          | Parameter | swigemaaktVinkjes                   |
| additional                                          | Parameter | lesgroep                            |
| additional                                          | Parameter | leerlingenMetInleveringStatus       |
| additional                                          | Parameter | leerlingProjectgroep                |
| additional                                          | Parameter | studiewijzerId                      |
| Authorization                                       | Header    | Bearer [access_token]              |

#### Returns

`206 Partial Content`, same shape as `GET /rest/v1/studiewijzeritemdagtoekenningen` in Homework.md, with one addition per item: `additionalObjects.leerlingenMetInleveringStatus`.

```json
{
  "items": [
    {
      "$type": "studiewijzer.RSWIDagToekenning",
      "links": [
        {
          "id": 1234567890123,
          "rel": "self",
          "type": "studiewijzer.RSWIDagToekenning",
          "href": "https://api.somtoday.nl/rest/v1/studiewijzeritemdagtoekenningen/1234567890123"
        }
      ],
      "permissions": [],
      "additionalObjects": {
        "leerlingenMetInleveringStatus": {
          "$type": "wrappers.NonLinkableWrapper",
          "items": [
            {
              "$type": "studiewijzer.RToekenningMetInleveringStatus",
              "toekenningId": 1234567890123,
              "leerlingId": 1234567890123,
              "status": "TE_BEOORDELEN",
              "verzendDatum": "2026-09-30T16:56:06+02:00"
            }
          ]
        },
        "lesgroep": { "...": "a lesgroep.RLesgroep object, see Homework.md" }
      },
      "...": "the rest of the fields documented for this endpoint in Homework.md"
    },
    ...
  ]
}
```

`status` values seen: `TE_BEOORDELEN` and `AKKOORD`.

</details>

### Withdraw a submission `DELETE /rest/v1/studiewijzeritemdagtoekenningen/inlevering/[inleveringId]`
<details><summary>Click to open</summary>

Deletes an existing submission. `[inleveringId]` is the id from `inleveringen[].links[0].id` in `GET .../inleverdetails/[id]`.

#### Parameters

| Name          | Type   | Value                  |
|---------------|--------|------------------------|
| inleveringId  | URL    | [submission id]        |
| Authorization | Header | Bearer [access_token]  |

#### Returns

`200 OK` with an empty body. The assignment's `leerlingenMetInleveringStatus` in the listing endpoint above no longer lists a submission for this student afterward.

</details>
