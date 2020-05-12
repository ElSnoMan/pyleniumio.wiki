# Setup

https://reportportal.io/docs/Deploy-with-Docker

1. Install Docker and give it 3GB+ Memory
2. Download docker-compose.yml file from [the repo](https://github.com/reportportal/reportportal/blob/master/docker-compose.yml)
3. If on Windows, you have to configure the .yml file

    Change from unix to windows host in the `postgres` service:

    ```
    volumes:
      # For windows host
      - postgres:/var/lib/postgresql/data
      # For unix host
      # - ./data/postgres:/var/lib/postgresql/data
    ```

    Then uncomment this at the bottom of the file:

    ```
    # Docker volume for Windows host
    volumes:
      postgres:
    ```

3. docker-compose up

    ```bash
    docker-compose -p reportportal up -d --force-recreate
    ```

4. Visit the Report Portal UI by going to `<HOST>:8080`

    ```
    http://localhost:8080/ui
    ```

5. Login (change the password afterwards)

    ```
    default\1q2w3e
    or
    superadmin\erebus
    ```

# pytest plugin

https://github.com/reportportal/agent-python-pytest