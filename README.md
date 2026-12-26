# AiSeNa | D16 development checkpoint

AiSeNa evaluates network observations, device identity and policy enforcement. This is a partial source snapshot for review. It contains two Linux monitor modules and a Windows domain normalization helper. It does not install a service, provide the full application or enable enforcement.

## What to inspect

- [Topology](linux-monitor/topology.py) validates a graph and represents partial observations. A missing edge is not proof of disconnection.
- [Device types](linux-monitor/device_types.py) evaluates device classification evidence against the supplied catalog.
- [Domain normalization](windows/DomainName.cs) retains the selected subdomain when interpreting a URL.

Use Python 3 from linux-monitor and run `python -B -m unittest test_topology test_device_types`. The C# helper requires .NET 8 and implicit system and LINQ imports. It is included as source, without a Windows installer.

[Research notes](docs/Dottie-v1.md) · [MIT license and attribution](LICENSE.txt)
