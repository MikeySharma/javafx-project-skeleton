Run this command to initialize a project
```bash
mvn archetype:generate \
  -DarchetypeGroupId=org.openjfx \
  -DarchetypeArtifactId=javafx-archetype-simple \
  -DarchetypeVersion=0.0.6 \
  -DgroupId=com.splitms \
  -DartifactId=splitms-java \
  -Dversion=1.0-SNAPSHOT \
  -DinteractiveMode=false
```