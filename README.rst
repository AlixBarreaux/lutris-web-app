Getting the site up and running for development
===============================================

Install uv_, a fast Python package and virtualenv manager::

    curl -LsSf https://astral.sh/uv/install.sh | sh

.. _uv: https://docs.astral.sh/uv/

Clone the repository and install the Python dependencies::

    git clone https://github.com/lutris/website.git
    cd website
    uv sync

``uv sync`` creates a project-local ``.venv/`` and installs everything
from ``pyproject.toml``, including the ``dev`` dependency group
(ruff, pylint, coverage, ipdb, debug toolbar). System-level build
dependencies are still required to compile psycopg2, Pillow, and lxml::

    # Ubuntu / Debian
    sudo apt-get install build-essential git curl \
        imagemagick libxml2-dev libxslt1-dev libssl-dev \
        libffi-dev libpq-dev libjpeg-dev

    # Red Hat / Fedora
    sudo dnf install libpq-devel libxml2-devel libxslt-devel

Environment variables live in ``.env.local`` at the repository root.
Copy the sample below and fill in real values::

    DJANGO_SETTINGS_MODULE=lutrisweb.settings.local
    SECRET_KEY=changeme
    POSTGRES_DB=lutris
    POSTGRES_USER=lutris
    POSTGRES_PASSWORD=admin
    POSTGRES_HOST=localhost
    POSTGRES_PORT=5432
    REDIS_HOST=localhost
    REDIS_PORT=6379
    STEAM_API_KEY=your_steam_api_key
    DISCORD_CLIENT_ID=your_discord_client_id
    DISCORD_CLIENT_SECRET=your_discord_client_secret

Export ``UV_ENV_FILE`` in your shell (or add it to a direnv ``.envrc``)
so that every ``uv run`` command below automatically loads the env
file::

    export UV_ENV_FILE=.env.local

All subsequent examples assume this is set. If you'd rather be explicit,
pass ``--env-file .env.local`` to each ``uv run`` invocation instead.

Start the services (PostgreSQL and cache) with Docker or Podman::

    docker compose up -d

To build the frontend assets (javascript and css files), you'll need Node
and NPM available. The required Node version is pinned in ``.nvmrc``. If you
use NVM (https://github.com/creationix/nvm), switch to the correct version
before installing dependencies::

    nvm use
    npm install
    npm run build

To watch for file changes and recompile assets on the fly, you can run in a
separate terminal::

    npm run watch

If you want a database populated with real game data, download a snapshot
from the Github releases page and restore it:
https://github.com/lutris/website/releases

::

    # Install the PostgreSQL client tools if not already present
    # Ubuntu / Debian
    sudo apt install postgresql-client

    tar -xJf lutrisdb-20240629.tar.xz
    pg_restore -h localhost -p 5432 -U lutris -d lutris -F d /path/to/extracted-snapshot

The default password is ``admin`` as defined in ``.env.local``.

Run the database migrations::

    uv run ./manage.py migrate

You can create a new admin user with the command::

    uv run ./manage.py createsuperuser

The installer scripting documentation is not shipped with the website but
with the client, if you want to build the docs, you'll need to get the
client and compile the rst files into HTML. All this process is
automated::

    uv run make client
    uv run make docs

Once everything is set up correctly, you should be able to run the test
suite without any failures::

    uv run make test

Run the development server with::

    uv run make run

Services configuration (Docker / Podman)
=========================================

The app requires PostgreSQL and a Redis-compatible cache to run. Both are
defined in the ``docker-compose.yml`` at the repository root. Start them
with::

    docker compose up -d

To stop the containers::

    docker compose down

To wipe all data and start fresh::

    docker compose down -v

Cache
-----

The lutris website uses a Redis-compatible cache. The ``docker-compose.yml``
uses Valkey_, an open-source Redis fork maintained by the Linux Foundation.
It is a drop-in replacement for Redis and fully compatible with all existing
Redis client libraries and configuration.

.. _Valkey: https://valkey.io/

PostgreSQL
----------

The ``docker-compose.yml`` runs PostgreSQL 18.

Dropping all tables from the database::

    drop schema public cascade;
    create schema public;

Backing up the database::

    pg_dump lutris > lutris.sql

Restoring a backup::

    psql lutris < lutris.sql

To automate backups, make sure the Unix user has superuser privileges on
PostgreSQL and run this script with cron::

    cd /srv/backup/sql
    backup_file="lutris-$(date +%Y-%m-%d-%H-%M).tar"
    pg_dump --format=tar lutris > $backup_file
    gzip $backup_file


Devcontainers
=============

VSCode is recommended as a primary IDE for development. It provides an out of the box support for `devcontainers` -
a modern full-featured development environment.

Prerequisite
------------

Latest version of VSCode with `devcontainers <https://code.visualstudio.com/docs/devcontainers/containers>`_ extension and
Docker installed on your system.

After cloning the project choose the ``Reopen in Container`` option from the VSCode menu.
The bootstrap process will run automatically during the initial execution, encompassing all the steps mentioned in this
tutorial.

Reset devcontainers env
-----------------------

- From the menu, opt for the ``Reopen Folder Locally`` choice.
- Wait until all containers have been stopped, which may take up to 10 seconds.
- Proceed to remove the SQL DB volume using the command::

    docker rm lutris-website_devcontainer_lutrisdb_1
    docker volume rm lutris-website_devcontainer_postgres_data

- Finally, select the ``Rebuild and Reopen in Container`` option from the VSCode menu.
