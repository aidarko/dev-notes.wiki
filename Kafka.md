```bash
# Read AVRO 
./bin/kafka-avro-console-consumer --bootstrap-server localhost:9092 --consumer.config <secure_properties_path> \
    --topic <my_topic> \
    --property print.key=true --property key.deserializer=org.apache.kafka.common.serialization.StringDeserializer \
    --property schema.registry.url=https://<my-schema-registry-url>
```

```bash
# Producing messages in kafka line by line

export CONFLUENT_HOME=<confluent-home>
export BROKER_LIST=localhost:9092
export TOPIC=<topic>
input="input_file.txt"

while IFS= read -r line
do
  echo "$line" | ${CONFLUENT_HOME}/bin/kafka-console-producer \
             --broker-list ${BROKER_LIST} \
             --topic ${TOPIC}
  sleep 5
done < "$input"
```

## Truststore and keystore

https://www.confluent.io/blog/apache-kafka-security-authorization-authentication-encryption/?_ga=2.259408909.688677908.1615137385-1112432842.1603103737

> We need to generate a key and certificate for each broker and client in the cluster. 
The common name (CN) of the broker certificate must match the fully qualified domain name (FQDN) 
of the server as the client compares the CN with the DNS domain name to ensure that it is connecting 
to the desired broker (instead of a malicious one).

> keystore, which stores each application’s identity

> truststore stores all the certificates that the application should trust
Importing a certificate into one’s truststore also means trusting all certificates that are signed by that certificate. 