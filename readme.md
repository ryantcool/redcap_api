# Redcap Project Backup via API Tokens

### Getting Started

---

- Usage: `redcap_backup --pi <pi-name> --type <records | project>`

- [Config Template](https://github.com/ryantcool/redcap_api/blob/main/configs/config.json.template) <sup>[\[1\]](#note_1)</sup>

```
{
    "output_directory": "/path/to/output/",
    "redcap_url": "https://your-project/api/",
    "export": {
        "project": {
            "content": "project_xml",
            "exportDataAccessGroups": "true",
            "exportFiles": "true",
            "exportSurveyFields": "true",
            "format": "xml",
            "returnFormat": "xml",
            "returnMetadataOnly": "false",
            "token": ""
        },
        "records": {
            "action": "export",
            "content": "record",
            "csvDelimiter": ",",
            "exportCheckboxLabel": "false",
            "exportDataAccessGroups": "false",
            "exportSurveyFields": "false",
            "format": "csv",
            "rawOrLabel": "raw",
            "rawOrLabelHeaders": "raw",
            "returnFormat": "json",
            "token": "",
            "type": "flat"
        }
    },
    "tokens": [
        {
            "pi": "SuPerSeCr3tT0k3N"
        }
    ]
}
```

- `tokens`: This is where you store the api tokens for each redcap project
  - `pi-name`: The name of the pi
  - `api-token`: The api token associated with that pi's project
- `output_directory`: The full file-path on the system to where you want the backup to be saved

### Notes

<!----><a name="note_1"></a>

1. Currently needs to be placed in same directory as script
