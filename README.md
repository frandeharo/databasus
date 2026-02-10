# Databasus on Railway

Deploy [Databasus](https://github.com/databasus/databasus) on Railway with persistent storage.

Databasus is an open-source, self-hosted database backup management tool that supports PostgreSQL, MySQL, MariaDB and MongoDB.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/XXXXX)

## Deploy

1. Click the **Deploy on Railway** button or run manually:

```bash
railway login
railway init
railway up
```

2. Once deployed, go to your service in the Railway dashboard.

3. Navigate to **Settings > Networking > Public Networking**.

4. Click **Generate Domain**.

5. **Important:** Set the **Port** to `4005` in the domain configuration.

   ![Port config](https://img.shields.io/badge/Custom_Port-4005-blue)

   > Databasus listens on port 4005. Railway needs to know this to route traffic correctly.

6. Open the generated URL in your browser to access the Databasus dashboard.

## Volume

A persistent volume at `/databasus-data` is required. All configuration, internal databases, and backup metadata are stored there and persist across redeploys.

### Using the Deploy button (template)

The volume is created automatically — no action needed.

### Using `railway up` (CLI)

Volumes are **not** created automatically via CLI. You need to add it manually after the first deploy:

**Option A — CLI:**

```bash
railway volume add --mount-path /databasus-data
```

**Option B — Dashboard:**

1. Go to your Railway project > service
2. **Settings > Volumes > Add Volume**
3. Set mount path to `/databasus-data`
4. Redeploy the service

## Configuration

All configuration is done through the Databasus web dashboard — no environment variables are required for basic setup.

Refer to the [official documentation](https://github.com/databasus/databasus) for advanced configuration options.
