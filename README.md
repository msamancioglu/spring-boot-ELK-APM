# Spring Boot ELK APM Observability example project

Example for Monitorin Spring Boot Application using ELK APM stack with Java agent. Added build.gradle as follows.

```gradle

bootRun {
    jvmArgs = [
        "-javaagent:${projectDir}/apm/elastic-apm-agent.jar",
        "-Delastic.apm.service_name=apm-demo",
        "-Delastic.apm.application_packages=com.example",
        "-Delastic.apm.server_url=http://localhost:8200",
        "-Delastic.apm.environment=local"
    ]
}
```


### Download APM Java Agent

```bash
curl -L -o apm/elastic-apm-agent.jar https://oss.sonatype.org/service/local/artifact/maven/redirect\?r\=releases\&g\=co.elastic.apm\&a\=elastic-apm-agent\&v\=LATEST
```


### Spin up Containers

```sh
docker compose up -d
```

### Set file access rights for filebeat.yml as follows

```sh

sudo chown root:root filebeat.yml
sudo chmod 600 filebeat.yml
```

### Generate gradle wrapper

```sh
gradle wrapper --gradle-version 8.5
```

### Run app

```sh
./gradlew bootRun
```