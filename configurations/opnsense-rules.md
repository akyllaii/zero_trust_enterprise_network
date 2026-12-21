# OPNsense Firewall Rules and Dynamic Access Control

## 1. Overview

OPNsense is used as the central firewall and routing platform in the Zero Trust enterprise network. Firewall rules control communication between network segments and restrict access to protected resources.

## 2. Firewall Rules

The firewall configuration includes rules for:
- Controlling traffic between VLANs.
- Restricting access to protected network resources.
- Allowing required management and monitoring communication.
- Controlling VPN client access to internal services.

See the screenshots below for examples of the configured firewall rules.

## 3. Dynamic Access Control

Dynamic access restriction is implemented using the OPNsense firewall alias:

`ZT_RESTRICTED_CLIENTS`

The Policy Engine communicates with the OPNsense API and dynamically adds or removes the VPN client's IP address from this alias based on the calculated risk score.

### Normal State

Initially, the VPN client's tunnel IP address (`10.8.0.2`) is not present in the restricted alias. Access to the protected Database Server is permitted according to the firewall policy.

### Restricted State

When the calculated risk score reaches the restriction threshold, the Policy Engine adds `10.8.0.2` to `ZT_RESTRICTED_CLIENTS`.

The firewall rules use this alias to restrict the VPN client's access to the protected Database Server.

### Recovery

When the recovery conditions are satisfied, the Policy Engine removes the client's IP address from the alias, restoring access according to the normal firewall policy.

## 4. Screenshots

The screenshots in this repository demonstrate:
- OPNsense firewall rule configuration.
- `ZT_RESTRICTED_CLIENTS` alias before and after restriction.
- Dynamic changes to the alias during the experiment.
