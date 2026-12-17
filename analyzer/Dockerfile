FROM grafana/grafana:latest

LABEL description="Offline-ready Grafana Analyzer for SUSE supportconfig Alloy CSV metrics"

RUN grafana cli plugins install yesoreyeram-infinity-datasource

ENV GF_AUTH_ANONYMOUS_ENABLED=true \
    GF_AUTH_ANONYMOUS_ORG_ROLE=Admin \
    GF_AUTH_DISABLE_LOGIN_FORM=true \
    GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH=/etc/grafana/provisioning/dashboards/supportconfig-alloy.json

COPY provisioning/ /etc/grafana/provisioning/
