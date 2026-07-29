# Generated TLS material for Wazuh indexer / manager / dashboard.
#
# Run from the repository root:
#   docker compose -f generate-certs.yml run --rm generator
#
# Expected files (do not commit):
#   root-ca.pem, root-ca-manager.pem
#   admin.pem, admin-key.pem
#   wazuh.indexer.pem, wazuh.indexer-key.pem
#   wazuh.manager.pem, wazuh.manager-key.pem
#   wazuh.dashboard.pem, wazuh.dashboard-key.pem
