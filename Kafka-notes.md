```bash
# Read AVRO 
./bin/kafka-avro-console-consumer --bootstrap-server localhost:9092 --consumer.config <secure_properties_path> \
    --topic <my_topic> \
    --property print.key=true --property key.deserializer=org.apache.kafka.common.serialization.StringDeserializer \
    --property schema.registry.url=https://<my-schema-registry-url>
```