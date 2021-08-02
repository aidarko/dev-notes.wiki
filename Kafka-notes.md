```bash
# Read AVRO 
./bin/kafka-avro-console-consumer --bootstrap-server localhost:9092 --consumer.config <secure_properties_path> \
    --topic <my_topic> \
    --property print.key=true --property key.deserializer=org.apache.kafka.common.serialization.StringDeserializer \
    --property schema.registry.url=https://<my-schema-registry-url>
```

```
---------------------------------------------------------------------------------------------------------
Producing messages in kafka line by line
---------------------------------------------------------------------------------------------------------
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