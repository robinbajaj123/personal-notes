You're absolutely right — and thank you for double-checking.

✅ Confirmed: The official Apache Kafka 4.0.0 download does not ship with a config/kraft/ folder.

Instead, Kafka 4.0 expects you to create the configuration files manually for KRaft mode, since ZooKeeper is fully removed in Kafka 4.0+ and there is no out-of-the-box sample KRaft config like in 3.x releases.

✅ What You Should Do: Create config/kraft/server.propertiesYourself

Here’s how you can manually create a minimal server.properties file to run Kafka 4.0 in KRaft (self-managed metadata) mode.

📁 Step 1: Create the Folder

mkdir config\kraft
📝 Step 2: Create config/kraft/server.properties

Put the following content into the file:

# config/kraft/server.properties

# Unique node ID for the broker
node.id=1

# Kafka listeners (adjust IP if needed)
listeners=PLAINTEXT://localhost:9092

# Advertised listeners
advertised.listeners=PLAINTEXT://localhost:9092

# Controller quorum voters (self-managed metadata)
controller.quorum.voters=1@localhost:9093

# Role of this node: both broker and controller
process.roles=broker,controller

# Log directories
log.dirs=/tmp/kraft-combined-logs

# Metadata storage location
metadata.log.dir=/tmp/kraft-metadata

# Cluster ID will be injected here after formatting
🛠 Step 3: Generate Cluster ID

bin/kafka-storage.sh random-uuid
Copy the output UUID.

💾 Step 4: Format Kafka storage

bin/kafka-storage.sh format -t <your-cluster-id> -c config/kraft/server.properties
▶️ Step 5: Start Kafka Broker

bin/kafka-server-start.sh config/kraft/server.properties
✅ Optional: Windows .bat equivalent

If you're on Windows, use:

bin\windows\kafka-storage.bat random-uuid
bin\windows\kafka-storage.bat format -t <cluster-id> -c config\kraft\server.properties
bin\windows\kafka-server-start.bat config\kraft\server.properties
✅ Summary

Step
What to Do
🛠 Missing config/kraft?
Yes — must be created manually in Kafka 4.0
📄 Create server.properties
Define both broker + controller roles
⚙️ Format storage
kafka-storage format ...
🚀 Start Kafka
kafka-server-start config/kraft/server.properties
Would you like me to generate a .zip with kraft/server.properties ready to use for Windows?

