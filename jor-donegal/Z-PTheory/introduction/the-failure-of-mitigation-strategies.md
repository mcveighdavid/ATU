# The failure of mitigation strategies

Sadly, most of the previous discussion has resulted in porous security and a never-ending litany of breaches. There are some underlying truths that may not be obvious.

1. A firewall really is like a wall, the technology we have used for fortifications for thousands of years. The downside is that once you are inside the wall, it provides no protection. Once an attacker bypasses the firewall, it is just a false sense of security. There are many techniques which allow you to do this, we cover these in security modules and wherever we teach penetration testing.
2. A Firewall is just another computing appliance with conventional hardware, custom ASICs, software, and applications. And just like any such device, it has bugs and vulnerabilities which can be exploited. Review any of the common vulnerability listings in public databases. A firewall is yet another device where we chase our tails deploying patches months after vulnerabilities have been identified.
3. Misconfiguration is one of the main underlying reasons for vulnerability, as is poor configuration for convenience. I normally implement two layers of quality assurance and firewall configuration, and in large projects with branch offices we always centralise configuration and use management tools to deploy it.
4. Some of the services provided by firewalls required dynamic situational awareness. Unless the firewall is receiving dynamic updates, it does not have this. Unless the firewall is under maintenance, it does not have this. When we audit sites, it is rare to find a firewall in maintenance.

In a publication from early 2020, I list some of the problems and mitigations; none involve the use of firewalls! \[3].

From the perspective of a business, properly implementing systems is difficult and expensive. The formal processes around making ads moves and changes, take time and result in cost. Businesses have typically rejected these costs, and this is one of the underlying reasons for such pervasive poor security. Many commentators believe that punitive penalties like those associated with GDPR are the only way of dealing with this issue.

Another underlying cause for poor security is convenience. I really want to be able to manage my fleet of nuclear reactors from an open Wi-Fi in a coffee shop while not playing Doom on my work laptop, why would there be a problem with that? Businesses reject the inconvenience associated with proper security practice. I have seen countless cases where businesses have left their infrastructure wide open, because it was easier to access.

Strategic planning is normally based around Governance, Risk management, and Compliance with legislation (GRC). At the board level of the company, this is where the costs and implications of poor security is weighed against the cost of implementing good security. Unfortunately, in many jurisdictions it is cheaper to have breaches than to implement proper security. After all, most of the cost may be borne by your customers who may have no recourse. The big picture is that we know how to do things better, but we do not do so for economic reasons. The strategic solution to security does not lie in technical initiatives, it lies in using legislation and regulation to rebalance the risk equation.

\[1] ISA 62443-1-1, ISA, 29th October 2007.

\[2] Flexera, "Vulnerability Review 2018 – Global Trends." \[Online]. Available: https://www.flexera.com/media/pdfs/research-svm-vulnerability-review-2018.pdf

\[3] ORaw, J. and Laverty, D., 2020, June. Restricting Data Flows to Secure Against Remote Attack. In 2020 International Conference on Cyber Security and Protection of Digital Services (Cyber Security) (pp. 1-4). IEEE.
