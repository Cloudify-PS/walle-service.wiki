1. Each VM in blueprint must have floating IP address. 

2. VMs must be configured only with fabric plugin.

3. Agents must be disabled.

4. Plugins must be used only from the list:
  - https://github.com/0lvin/cloudify-script-plugin/archive/1.4-build.zip
  - https://github.com/cloudify-cosmo/cloudify-fabric-plugin/archive/1.4.1.zip
  - https://github.com/0lvin/cloudify-openstack-plugin/archive/1.4-build.zip

  We can add new plugin by request.

5. Plugin installations for nodes is not allowed

6. Some workflows are forbidden
  - diamond_agent
  - scale
