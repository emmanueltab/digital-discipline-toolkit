# DNS Domain Blocking

## What is DNS?
DNS (Domain Name System) is what translates a domain name like `youtube.com` into an IP address, a enumerical representation of devices in networks, your device can connect to.

This is what happens when you type `youtube.com` into the address bar of your browser:
1. Your computer askes the DNS server what is the IP address of `youtube.com`.
2. The DNS server figures out the IP address either from its own records or by asking other DNS servers, providing you with the IP addresses pointing YouTube's servers.
3. Your computer makes a requet to YouTube's web server at the IP address provided by the DNS. YouTube's server receives the request, and sends back the content of the home page.

![](./dns_request.png)

Commonly used public DNS servers include Google DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`).

If we control the DNS server that translates our requests, we can selectively filter out domains we don't wish us or our computer to request. We can configure the DNS to reply an address that would cause attempts to connect fail, such as `0.0.0.0`. The browser gives up and throws an error message, blocking us from visiting that website.

![](./dns_block.png)

### Limitations
- Device-level DNS can be changed by anyone with admin access to the device
- A determined person can switch to a different DNS provider manually
- Use this in combination with the hosts file blocklist for a stronger defense

## Block domains on your DNS
You have various options when it comes to setting up a DNS with a domain blocking. Easier approaches comes with less control. More technical places more control in your hands, but also the responsibility of keeping your own DNS server running and working correctly. Many common DNS domain blocking solution also provides ads blocking functionalities.

| Section | Description | Difficulty |
|---------|-------------|------------|
| [openDNS](opendns.md) | Cisco-providerd DNS service with customized domain blocking | Easy |
| [Self-hosted Pi-Hole filter](pihole.md) | Self-hosted DNS filtering service | Medium |

TODO: List options for DNS blocking, from least technical to most technical. Weight their pros and cons. We'll have an article for each option.

Each option gets its own article. List prerequisites (hardware, software, skills, etc.).

## Using your DNS on your device
After setting up your DNS server, see [this guide](setting-dns.md) on how to use them on your devices or your entire home network.

