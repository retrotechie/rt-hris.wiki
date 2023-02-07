## Contents
- [Wrapper](#1-wrapper)
- [Pipeline](#2-pipeline)

### 1. Wrapper

- Source Code Management
  - Git
    - Repository URL: `https://github.com/retrotechie/rt-hris.git`
    - Branch Specifier: `**`

- Build Triggers
  - Poll SCM
    - Schedule: `*****`

- Build Environment
  - `Add timestamps to the Console Output`

- Build Steps
  - Execute shell: Command 
  
```shell
cat <<-EOF > ./src/main/resources/application.properties 
spring.datasource.url = jdbc:mysql://localhost:3306/<<real_db_name>>
spring.datasource.username = <<real_db_user_name>>
spring.datasource.password = <<real_db_user_pwd>>
spring.jpa.hibernate.ddl-auto = update
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5Dialect

server.port = 8082
EOF
```

- Invoke Gradle script
  - Use Gradle Wrapper
    - Tasks: build

- Execute shell
  - Command:

```shell
git submodule update --init --recursive
cd ./src/main/frontend
ls
```

### 2. Pipeline

- Build Triggers
  - Poll SCM
    - Schedule: `*****`

- Pipeline
  - Definition: `Pipeline script from SCM`
    - SCM: `Git`
      - Repository URL: `https://github.com/retrotechie/rt-hris.git`
      - Branches to build: `develop`
    - Script Path: `Jenkinsfile`
