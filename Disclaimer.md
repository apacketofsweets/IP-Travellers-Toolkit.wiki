This Toolkit is designed for use in performing risk assessments, Internet vulnerability research and red-team penetration testing exercises.

While the Toolkit does not perform any exploits on remote systems, it does identify potentially vulnerable services that could lead to exploitation. Use this information responsibly, and in-keeping with all your local laws as well as Internet-etiquette (i.e. don't be a dick).

### Port-scanning functionality
The Toolkit uses port scanning to identify systems and runs queries against public-facing systems to identify if a particular service is running. This is legal in the vast majority of countries, but ensure you are in-keeping with your country of residence's laws when using this Toolkit.

### Interactions with remote servers
Also, a quick note on the legality of some of the read-only interactions the Toolkit performs - specifically the VNC module, which finds VNC servers open to the Internet without authentication and takes a screenshot of what that server is displaying.

From an unauthorised access perspective, these systems are publicly available and have had steps taken by its administrator to make it public (i.e. add port forwarding rules, disabling authentication etc.) then we can only assume that its owners have deliberately wanted their server to be open to anyone - much in the same way as a HTTP/HTTPS web server. 

That said, if you do find a service that you believe should not be open to the Internet, be a good guy and report it to its owner (or their ISP as listed in the Whois listing for their IP) so they can evaluate whether they need to take that system off the public Internet..