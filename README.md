
# Passive Income from Bandwidth Sharing

An Ansible-based deployment system for managing multiple bandwidth/resource sharing services in isolated network environments. This project helps you safely run and monitor various passive income services while ensuring proper resource limits and network isolation.

## Key Features

- 🔒 Secure network isolation for passive income services
- 🐳 Containerized services with resource management
- 🤖 Automated deployment via Ansible
- 📊 Built-in monitoring and notifications
- 💰 Support for multiple income streams
- 🛡️ Preconfigured security measures

## Features

### Passive Income Services (Isolated Network)
- Multiple bandwidth/resource sharing services with built-in resource limits:

#### Service Registration

Before deploying the services, you need to register accounts with each service you plan to use. You can use the following referral links to sign up (these may provide additional bonuses):

- [Bitping](https://bitping.com)
- [EarnApp](https://earnapp.com/i/apf5slx)
- [EarnFM](https://earn.fm/ref/ANDRCFED)
- [Honeygain](https://r.honeygain.me/CYPH367A33)
- [IPRoyalPawns](https://pawns.app/?r=706915)
- [MystNodes](https://mystnodes.co/?referral_code=sEpC6aVP7Fdt2Typ1B0Dt50JM36wW2GjUNNYUE17) (**Important**: To register your node, you must connect to the server from a different network - e.g., through VPN - and access https://IP_OF_MACHINE_RUNNING_NODE:4449/#/dashboard to complete registration)
- [PacketStream](https://packetstream.io/?psr=3lyO)
- [ProxyRack](https://peer.proxyrack.com/ref/fd2xrvrniqe3zrlthphhe9ftl0kh7dsnvtqivkzc)
- [Repocket](https://link.repocket.com/iLAH)
- [Traffmonetizer](https://traffmonetizer.com/?aff=232219)

Make sure to save your credentials and API keys after registration - you'll need them for the `vault.yml` configuration.

**Note about MystNodes Registration**: Due to network isolation, the MystNodes registration process requires special handling. After deploying the node:
1. Connect to your server from a different network (e.g., through VPN)
2. Access https://IP_OF_MACHINE_RUNNING_NODE:4449/#/dashboard
3. Complete the node registration process
4. The node should appear in your MystNodes dashboard after registration

#### Service Specifications

| Service | CPU Limit | Memory Limit | ROI | Hardware Support | Deployment Type | Dashboard |
|---------|-----------|--------------|-----|------------------|-----------------|-----------|
| Bitping | 0.1 CPU | 70MB | Low | RPi 3,4,5 | Home/VPS | [Dashboard](https://bitping.com/dashboard) |
| EarnApp | 1.0 CPU | 256MB | Medium | RPi 4,5 (3 with RAM) | Home only | [Dashboard](https://earnapp.com/dashboard) |
| Honeygain | 0.2 CPU | 35MB | Medium | RPi 3,4,5 | Home only | [Dashboard](https://dashboard.honeygain.com) |
| MystNodes | Unlimited* | 128MB | High | RPi 3,4,5 | Home/VPS | [Dashboard](https://IP_OF_MACHINE_RUNNING_NODE:4449/#/dashboard) |
| Traffmonetizer | 0.1 CPU | 35MB | Very Low | RPi 3,4,5 | Home/VPS | [Dashboard](https://app.traffmonetizer.com) |

*MystNodes CPU is dynamically managed based on network activity

Each service includes:
- Automatic container restart on failure
- Log rotation (10KB max, 1 file)
- Network isolation via Docker network
- Resource monitoring and limits
- Watchtower update notifications

## Prerequisites

1. **Service Accounts**:
   - Register accounts for each service you plan to use (see [Service Registration](#service-registration))
   - Save your credentials and API keys for the `vault.yml` configuration

2. **System Requirements**:
   - Ubuntu/Debian-based system with:
     - Ansible installed and configured
     - Docker installed and configured for your user
   - SSH access with sudo privileges
   - Git installed
   - For management and maintenance, this repository should be installed: git clone https://github.com/cyph3ramfm/home_lab_lite_setup.git

## Quick Start

1. **Configure Deployment**:
   ```bash
   # Setup secrets (required)
   cp group_vars/vault.yml.template group_vars/vault.yml
   # Edit vault.yml with your credentials
   ansible-vault encrypt group_vars/vault.yml
   
   # Configure deployment (optional)
   nano group_vars/main.yml  # Enable/disable services and configure paths
   nano inventory/hosts      # Configure target hosts

   # If you haven't already, ensure Docker is running and your user has permissions
   sudo systemctl start docker
   sudo usermod -aG docker $USER
   ```

2. **Deploy**:
   ```bash
   ansible-playbook deploy_passive_income_playbook.yml -i inventory/hosts --ask-vault-pass --ask-become-pass
   ```

## Configuration Files

- `group_vars/main.yml`: Main configuration file
  - Service enable/disable flags
  - Network settings
  - Data paths and domains
  - Resource limits

- `group_vars/vault.yml`: Encrypted secrets (generated from template)
  - Credentials and API keys
  - Email settings
  - Device names and tokens

## Service Management

### Network Isolation and Security

#### Network Architecture
- Passive income: `passive_income_network_isolated` (172.99.3.0/24)
  - Completely isolated from main network
  - No cross-network communication allowed
  - Independent DNS resolution
  - Direct internet access only

#### Security Measures
1. **Network Separation**:
   - Dedicated Docker network for passive income services
   - No shared networks between services
   - Network validation in deployment prechecks

2. **Access Control**:
   - No exposed ports to host network by default
   - Service-specific port exposure when required
   - Minimal container privileges

3. **Resource Protection**:
   - CPU and memory limits per container
   - Disk space quotas for data directories
   - Log rotation to prevent disk fill

4. **Monitoring**:
   - Container health checks
   - Resource usage tracking
   - Network traffic monitoring
   - Automated security updates via Watchtower

### Resource Management

#### Service Resource Limits
Each service has predefined CPU/memory limits optimized for:
- Stable operation
- Minimal system impact
- Maximum earning potential
- Hardware compatibility (RPi vs VPS)

See [Service Specifications](#service-specifications) for detailed limits.

#### Data Management
- Persistent data stored in `/var/docker_data/passive_income/<service>`
- Automatic log rotation (10KB max, 1 file)
- Container-specific volume mounts
- Regular cleanup of temporary files

## Troubleshooting

### Configuration Issues

1. **Vault Access**:
   ```bash
   ansible-vault edit group_vars/vault.yml    # Edit encrypted file
   ansible-vault decrypt group_vars/vault.yml  # Decrypt (careful!)
   ansible-vault encrypt group_vars/vault.yml  # Re-encrypt
   ```

3. **Network Issues**:
   ```bash
   # Check network isolation
   docker network inspect passive_income_network_isolated
   
   # Test connectivity from inside container
   docker exec <container_name> ping 8.8.8.8
   
   # View container network settings
   docker inspect <container_name> | grep -A 20 "NetworkSettings"
   ```

### Service-Specific Diagnostics

1. **Bitping**:
   - Verify login: `docker logs bitping | grep "Successfully logged in"`
   - Check node status: `docker exec bitping bitping-node status`

2. **EarnApp**:
   - Check device registration: Access https://earnapp.com/r/<device_id>
   - Verify bandwidth usage: `docker stats earnapp`

3. **Honeygain**:
   - Login verification: `docker logs honeygain | grep "logged in"`
   - Device status: Check dashboard at https://dashboard.honeygain.com

4. **MystNodes**:
   - Service health: `docker exec mystNodes service status`
   - Network test: `docker logs mystNodes | grep "quality"`
   - **Node Registration**: 
     - Connect to server from different network (use VPN)
     - Access https://IP_OF_MACHINE_RUNNING_NODE:4449/#/dashboard
     - Complete registration process
     - Verify node appears in dashboard

5. **Traffmonetizer**:
   - Token validation: `docker logs traffMonetizer | grep "token"`
   - Resource limits: Monitor CPU usage due to high utilization

### Common Issues

1. **Container Won't Start**:
   - Check logs: `docker logs <container_name>`
   - Verify resource limits in compose templates
   - Ensure network exists: `docker network ls`

2. **Authentication Failures**:
   - Validate credentials in `vault.yml`
   - Check for service API changes
   - Verify container can reach service endpoints

3. **Resource Constraints**:
   - Monitor with `docker stats`
   - Adjust limits in compose templates
   - Consider hardware requirements per service

4. **Network Isolation**:
   - Run prechecks: `ansible-playbook deploy_passive_income_playbook.yml --tags prechecks`
   - Verify no direct access to main network
   - Check DNS resolution inside containers

## Adding New Services

1. Create new role in `roles/`:
   ```
   roles/my_service/
   ├── tasks/
   │   └── main.yml
   └── templates/
       └── my_service.yml.j2
   ```

2. Add role to `deploy_home_lab_lite_playbook.yml`
3. Add configuration to `group_vars/main.yml`
4. Add secrets to `group_vars/vault.yml.template`

## Contributing

1. Fork the repository
2. Create feature branch
3. Follow existing patterns for:
   - Role structure
   - Resource limits
   - Network isolation
   - Secret management
4. Submit pull request

## License

This project is licensed under the MIT License.