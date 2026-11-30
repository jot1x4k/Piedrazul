FROM quay.io/keycloak/keycloak:26.4
COPY ./piedrazul-realm.json /opt/keycloak/data/import/piedrazul-realm.json
ENTRYPOINT ["/opt/keycloak/bin/kc.sh", "start", "--import-realm"]