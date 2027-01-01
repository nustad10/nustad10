<p align="center">
  <img src="banner.svg" width="840" alt="Nustad, Minecraft server developer">
</p>

Hi, I'm Nustad. I'm a developer for [Stoneworks](https://stoneworks.gg), a Minecraft survival network that has peaked at 500+ players online. I write plugins, look after the servers they run on, and track down whatever is making things lag, crash or drop players.

### What I use

<p align="center">
  <img src="tools.svg" width="624" alt="Java, JavaScript, Python, PHP, C#, Linux, Docker, MySQL and Redis">
</p>

Mostly Java, with JavaScript, Python, PHP and C# when the job needs it. The servers are Paper, Folia, Velocity and NeoForge on Ubuntu, with Docker, Pterodactyl, nginx, MySQL, MongoDB and Redis around them.

### Things I've built

| Project | What it does |
| :-- | :-- |
| **Paper fork** | A custom build of the Paper server. It held close to 20 TPS with 500 simulated players. |
| **Lagfinder** | Finds what's slowing a Minecraft server down, like big farms, lag machines and slow plugins. |
| **NetProbe** | Shows which plugins and packet types are using up a server's bandwidth. |
| **ViaVersion fork** | Adds Minecraft 26.4 support, so 26.3 and 26.4 players can join servers on either version. |
| **Geyser fork** | Sends packets sooner. Cut Bedrock chat delay from about 10 ms to 5 ms in lab tests. |
| **Panel add-ons** | Server groups, safe restarts, bulk plugin updates and crash alerts for Pterodactyl. |

I've also built more than 40 plugins for Stoneworks, including land claims, professions, travel, seasonal events and staff tools, plus Discord bots and websites for the staff. Outside of that I've done private performance work for other large networks.

### A bug from December

One of our servers froze for 2 seconds out of nowhere. A plugin's daily self-check was writing 66,000 log lines at once, and everything had to wait for the console to catch up. It writes a short summary now, and the full list goes to a file.

### GitHub stats

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=nustad10&amp;hide_border=true&amp;border_radius=6&amp;background=102E37&amp;stroke=2F6D70&amp;ring=E0613F&amp;fire=F0805A&amp;currStreakNum=FFF3D2&amp;currStreakLabel=F8DCA6&amp;sideNums=F59A62&amp;sideLabels=FFF3D2&amp;dates=9FC0B8" alt="Total contributions, current streak and longest streak">
</p>

My repos are private, but I'm happy to talk through how any of this works.
