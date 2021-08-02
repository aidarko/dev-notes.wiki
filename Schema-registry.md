```bash
# Variables:
    baseUrl="http://localhost"
    subject="<subject>"

# Get subjects:
    curl -H "Accept: application/vnd.schemaregistry.v1+json" -X GET $baseUrl/subjects

# Get details about subject:
    curl -H "Accept: application/vnd.schemaregistry.v1+json" -X GET $baseUrl/subjects/$subject/versions/latest
    curl -H "Accept: application/vnd.schemaregistry.v1+json" -X GET $baseUrl/subjects/$subject/versions

# Compatibility:
    curl -X GET $baseUrl/config
    curl -X GET $baseUrl/config/$subject
    curl -X PUT -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"compatibility": "NONE"}' $baseUrl/config/$subject
    curl -X PUT -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"compatibility": "BACKWARD"}' $baseUrl/config/$subject

```