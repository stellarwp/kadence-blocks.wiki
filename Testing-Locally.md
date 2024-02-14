Tests can be run manually using your own database server and PHP. However, using the Docker container through docker-compose is the quickest way to get up and running with just a few commands.

- ### Prerequisites
    - Docker Desktop installed and running

- ### Steps
    - From the project directory:
        - Run `cp tests/codeception.env.example tests/codeception.env`
        - Update the desired `WP_VERSION` in tests/codeception.env
        - Update the desired `WP_TAG` in `.env`
        - Run `docker-compose up -d`

- ### Running tests
    - Unit  `npm run test-wpunit`
    - Acceptance  `npm run test-acceptance`