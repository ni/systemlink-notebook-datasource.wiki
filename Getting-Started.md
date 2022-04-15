# SystemLink Notebook Data Source

[![Build](https://github.com/ni/systemlink-notebook-datasource/workflows/CI/badge.svg)](https://github.com/ni/systemlink-notebook-datasource/actions?query=workflow%3A%22CI%22)

A Grafana plugin for SystemLink Enterprise, used for executing Jupyter notebooks and retrieving their results.

## Getting started

1. Install dependencies

   ```bash
   yarn install
   ```

2. Build the plugin
    - Development mode

    ```bash
    yarn dev
    ```

    - Watch mode

    ```bash
    yarn watch
    ```

    - Production mode

    ```bash
    yarn build
    ```

3. The build artifacts will be output to a `/dist` folder. You need to either copy or symlink this folder to your Grafana plugins folder (`C:\Program Files\GrafanaLabs\grafana\data\plugins` by default).

4. Ensure the [allow_loading_unsigned_plugins](https://grafana.com/docs/grafana/latest/administration/configuration/#allow_loading_unsigned_plugins) configuration is set in your Grafana configuration file, and then start the Grafana service. Any changes to the configuration file will require restarting the Grafana service to be pulled in.

## Connecting to enterprise-dev for local development

The NbParsingService does not have an ingress defined, so you must use port forwarding and [add a proxy route](https://grafana.com/docs/grafana/latest/developers/plugins/add-authentication-for-data-source-plugins/#add-a-proxy-route-to-your-plugin) to plugin.json:

```json
"routes": [
   {
      "path": "ninbparser",
      "url": "http://localhost:<port>/ninbparser"
   }
]
```

Note: Any changes to the plugin.json file will require restarting the Grafana service to be pulled in.

## Learn more

- [Build a data source plugin tutorial](https://grafana.com/tutorials/build-a-data-source-plugin)
- [Grafana documentation](https://grafana.com/docs/)
- [Grafana Tutorials](https://grafana.com/tutorials/) - Grafana Tutorials are step-by-step guides that help you make the most of Grafana
- [Grafana UI Library](https://developers.grafana.com/ui) - UI components to help you build interfaces using Grafana Design System
