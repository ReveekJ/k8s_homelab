.PHONY: check
check:
	helm lint chart
	helm template hermes chart --set webapp.oauthClientId=agent:validation --set voice.enabled=true >/dev/null
