# Home-Lab-Network
An ongoing personal project documenting the design, implementation, troubleshooting, and expansion of my home network and self-hosted infrastructure.

Project Status: **Ongoing Development**
  This document serves as a personal record of my experience building, maintaining, and troubleshooting a home network and self-hosted infrastructure. It includes both completed implementations and ongoing projects, along with lessons learned throughout the process. As my understanding of networking and cybersecurity develops, this documentation will continue to evolve.
The primary purpose of my network is to provide an environment where I can practice, experiment with, and learn to maintain computer networks. Besides that, it also serves as the most inconvenient convenience; it always appears like an easy task while constantly pushing me to my limits. 
 
Hardware:
  Xfinity Router
    A basic Comcast Xfinity router; I don't know the make and model off the top of my head. Central hub of the network, connecting the NAS and the Mesh Network under one umbrella.
  Eero Mesh Network Adapter (x3)
    Extending the network are three Eero mesh network adapters. The three Eero nodes expand wireless coverage throughout the house, allowing devices to connect through different access points         depending on signal quality and availability. This has significantly improved connectivity in areas that previously experienced weak or inconsistent Wi-Fi reception. I've noticed a much more      stable connection in places that used to be spotty. My phone used to get 30 Mbps and is now pulling anywhere between 130 and 160 Mbps; that's an average of almost a 400% increase in speeds.       With one mesh network adapter functioning as a gateway plugged into the router and the other two scattered between the basement and ground floor (Want to move the kitchen to the second            floor), the network feels much more robust and stable. Another feature of the mesh network is the ability to enable a guest network. This allows all my guests (and eventually IoT                  devices) to get all     the benefits of the mesh network, while also stopping their ability to interact with the devices on my primary network. I love my friends, but I love peace of mind         more.
    Currently in Bridge mode
    Guest Network enabled
  Ugreen DPx2800
    The meat and potatoes of my learning process. This is my first experience with Network Attached Storage (NAS). Currently running the Ugreen Operating System (UGOS) and plugged directly into       the router. With a 1TB Kingston SSD and a 4TB Seagate IronWolf HDD, it's essentially the brains behind everything running on the network. Software includes a Jellyfin media server via Docker,     uBitTorrent webUI via Docker, a Home Assistant network running Home Assistant Operating System (HAOS) in a virtual Machine, and Tailscale once again running on Docker. The Jellyfin server is      where most of my users interact with the network to stream media such as movies, music, and comic books. Each user account has a linked private folder, allowing users to access their personal     data from whichever device they choose. An external 4TB hard drive serves as a backup destination for important system and personal files, providing an additional copy of critical data in the     event of primary storage failure. This is where a copy of the system's backup automatically gets sent in case of catastrophic failure on the NAS's part. It also stores things like home video.     Backups of the whole NAS itself happen on a weekly basis, with a retention policy of about six weeks. Meaning the backup will be removed six weeks after its creation in hopes of saving space      on the external storage. I’ve yet to need to restore from backup, but I think I’ve set myself up for success for that eventuality. Total cost is ~$850 so far.
    Ugreen Operating System (UGOS)
    1tb SSD (Kingston)
    4tb HDD (Seagate IronWolf)
    8GB RAM
  goCoax MoCA Network adapters (x2)
    These bad boys can essentially turn coaxial cables into ethernet cables, allowing for hardwired connections ran through the walls of the house. I decided to go the MoCA route because              otherwise I would need to run ethernet cable through the house. This would be massive for getting a stable, high-speed, wired connection to the gaming computers in the house; one of which is      on the second floor, the other is in the basement, both of them are far from the router. Apparently having a 100ft ethernet cable running through your foyer is “Tacky” and “A tripping hazard”     so the effects of getting this operational will be visible and well-felt. This isn’t something I really wanna do considering I’d probably have to open multiple walls in my house for the cable     run AND I would have to patch the damage drywall AND repaint it all. I don’t plan on doing all that. 
    Currently not operational, see Roadblocks and their solutions/Wiring Woes/ for more detail.
  Various user computers, laptops, phones, and IoT devices

Software:
  Docker
  Jellyfin
    Private media server, containing locally stored Movies, Music, TV Shows, Home Video, Comics, and, eventually, User Manuals. Provides a server that computers, phones, and TVs can connect to to     play media wherever on the network. After every so slightly wrangling folder permissions, this works like a charm.
  Tailscale
    Virtual network, allowing remote connection to the NAS when not on the local network. Tailscale provides encrypted remote access to my NAS through a private virtual network. While this            introduces additional security considerations, it allows me to access network resources remotely without relying on traditional public-facing port forwarding. So far, only two devices are on      the virtual network: the NAS and the laptop I'm using to type this up while at work. But at least one more device will be added so a remote-user can access the Jellyfin Server.
  uBitTorrent
    WebUI for learning about 18th-century French sailors in the Caribbean.
    Not fully implemented, waiting on completion of Gluetun project.
  Gluetun
    Gluetun operates as a VPN gateway for designated Docker containers, routing their outbound network traffic through ProtonVPN without requiring the entire NAS or home network to use the VPN.       Important integration for uBitTorrent as it protects those historic ships from rogue waves and siren's song. Gluetun pipes the data running on specific ports through paid ProtonVPN                credentials. The point of doing it this way instead of running on the entire network is in the hope of keeping connection speeds as high as possible, which tend to degrade through a vpn.
    Currently not fully implemented. Upon startind the docker image, gluetun bootloops without establishing a secure connection.

Virtual Machine
  Running in UGOS' built-in hypervisor, HAOS enables local control of various IoT devices. This makes me sleep better knowing my lightbulb isn't talking to some unknowable server somewhere in the   world. This was the original idea that pushed me down the path of getting the NAS and learning networks. My eventual goal is to minimize unnecessary internet connectivity for devices that can     operate entirely within the local network. Another upside of using HA is getting to control IoT devices of multiple brands in one interface. I cannot stand how many apps I've had to download to   my phone just to turn on one lightbulb. I've learned the most about network discovery because of how visibility works when it comes to running servers in Docker vs. as a VM.
  
Roadblocks and their solutions
  Double NAT
    One of the most annoying problems I’ve encountered in this project was being unable to automatically discover IoT devices connected to the mesh network. Turns out the gateway node of the mesh     network that’s connected to the router was set as an automatic NAT, and as such, was assigning its own IP addresses to devices connected to it. The eero mesh network was initially configured     to operate in automatic DHCP and NAT mode, creating a separate subnet from the primary Xfinity network. Because Home Assistant was running on the primary network while many IoT devices were       connected to the eero subnet, automatic device discovery wasn't functioning as expected. Switching the eero system into bridge mode removed the additional routing boundary, allowing devices to    communicate and be discovered more easily. The solution I found was to run the gateway node as a bridge instead of a NAT. While stops the mesh from labeling connected devices under its naming     schema, it’s disabled some features of the mesh that I liked using, namely device profiles. Ultimately, I don’t think this is the final stage fix for this problem, but it’s technically            functioning how I need it to for now.
  Gluetun routing issues
    Still haven’t fully figured this out.
  Wiring Woes
    Not only is the house I’m running this network in from the late 80s, but so are all of its internal wiring and cables. Thankfully, that means I have coaxial cable run to most of the rooms in      the house. Unfortunately, all of the associated coaxial hardware (splitters and amplifiers and such) is from a time predating MoCA adapters. The hard limit that I’m facing with the current        hardware is the limited band that the splitters are operating on. The highest frequency rating I found on the existing splitters was 1000 MHz, while MoCA 2.5 operates at frequencies extending     from approximately 1125 MHz to 1675 MHz. This means the existing splitters may significantly attenuate MoCA signals, potentially preventing the adapters from communicating. Furthermore, the       coax amplifier, the thing that increased signal strength to an extent that it can reach the whole house, blows out those MoCA-rated bands regardless. Meaning this project is stalled until I       get new hardware, specifically two four-way coax splitters, an eight-way coax splitter, and probably a coaxial amplifier that doesn’t destroy the band I’m trying to use. Which is a shame          because the idea of being able to leverage decades-old infrastructure to help shore up my modern network is very appealing to me.
    Another, slightly less annoying, fact of integrating the old infrastructure is the wall switchboxes only have positive and negative wire ran to them. Most of the smart switches I’ve seen          require two more wires, a load and a lead wire, ran to the switchbox to power the onboard computers for the smart part of the smart switch. This is pretty fatal to the idea I had of setting       up a ton of smart switching, with on-board motion sensors, to help the Home Assistant network gather some input and operate automations. There are two possible solutions to this problem.
    
      Option 1 is hiring an electrician to rewire the entire house and run load/lead wires to each switchbox (or at least the ones I want to turn into smart switches, if it’s possible to cheap          out a bit) in the house. Which would be awesome, but the invoice associated would be just as brutal. Light research into the topic brought back an estimated $20,000-$30,000 for a full             rewiring of a house this size. That number is very out of scope of the budget for this project.
      
      Options 2 is separating removing the light switch from the equation entirely. Considering I can’t have the switch turn itself on in this case, I would have to leave each switch in the ON          position and just install smart bulbs and various sensors around the house. Which yes, that should give me the same functionality as what I want. But I can foresee some problems with this         solution as well.
        Problem the first, keeping switches on all the time is hard. People have so much muscle memory for “I’m leaving this room, I should switch the light off” that it would be difficult to             guarantee uptime. Theoretically, I could just tape down the switches but that’s pushing the aesthetic constraints that I’m operating under. 
        Problem the second, I would need to install a Zigbee or Z-Wave hub (essentially another network bridge) for these devices to communicate at all. This seams more doable as I know these             ecosystems integrate well with HA. It’s just yet another network to understand and maintain, so I’m scared to pull the trigger on it.
        
Future Plans and Aspirations:
  Moving IoT to guest network to increase segmentation
    Really the biggest thing gatekeeping me from this is not fully grasping how network discovery works. Specifically learning how to discover and address smart devices running on the guest           network via the Home Assistant Network running in the VM. It seems like there’s a lot of, for lack of a better term, IP translation errors. Maybe I can expand Home Assistant’s network search      parameters to include whatever address schema is being applied via the Eero mesh’s guest network. Ultimately, I’d like to get the Eero back to being a NAT since that enables some fun features     in the Eero app that I enjoy, like User Profiles and the ability to use specific Amazon Echo devices as mesh nodes.
  Gotta get more RAM for the NAS.
    With the creation of the Home Assistant VM and following some documentation, I had to provide HAOS with 2 cores of my NAS’s CPU and at least 4 GB of RAM. That’s straight up just 50% of all        computational power within the NAS. While the HAOS doesn’t fully use 100% of that dog-eared RAM all the time, this worries me as I’m not even fully operational with uBitTorrent yet, which I       can only assume has a somewhat sizeable hardware use rate. Who knows, maybe it’s superlightweight. With the price of RAM being what it is right now, I hope I’m wrong.
  Remote access to Jellyfin server
    I might already have this set up with Tailscale and Gluetun (when that’s operational). This is a major requirement for one of my users, who lives many states away from the local network, but     still wants to watch media on the Jellyfin server via their local TV. I think it would be quite simple to set it up for their computer, but I have no idea how I’m gonna get it on the TV. I        believe they have a Roku device, and I believe Roku has a Jellyfin app, but I’m not sure if it will be as simple as telling the Roku to look at the Tailscale network-assinged IPv4 address for     the Jellyfin server via the NAS’s IP on Tailscale.
  Local LLM
    This is where every pipdream leads to. Yes, I know I don’t have enough computational power to run one of these easily. Yes, I know how much a GPU with the proper VRAM requirements cost right      now. No, I will not lower my dreams and ambitions.





Brief
  Goal:
    Provide a safe and controlled environment to learn about networks. Create a digitized Library of Alexandria, aggregating as much local knowledge as possible. Automate as much as I can; become     Smart House (1999).
  Hardware:
    Xfinity Router (Rented)
    Eero Mesh Network Adapter (x3)
    Ugreen DPx2800
    Various user computers, laptops, and IoT devices
  Software:
    Docker
    Jellyfin
    Tailscale
    uBitTorrent
    Gluetun
  Virtual Machine
    Home Assistant OS

