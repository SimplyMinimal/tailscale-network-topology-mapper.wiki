# How do I use this tool?
## Initial Set Up
0. You will need Python3 and git installed.
1. `git clone https://github.com/SimplyMinimal/tailscale-network-topology-mapper`
2. `cd tailscale-network-topology-mapper`
3. `pip install -r requirements.txt`
4. Copy your ACL policy  into the contents of the example `policy.hujson` 
5. Edit `create-network-map.py` and change `COMPANY_DOMAIN="example.com"` to your actual company domain. You can also use an env variable "TS_COMPANY_DOMAIN" to specify the domain.
6. Run `python create-network-map.py` to generate your network map. It should produce an updated `network_topology.html` file that you can open in your browser. Whenever your policy changes just re-run `python create-network-map.py` to generate a new map.

## Automatically update Network Map on Push
If you would like to have the network map be automatically updated whenever you push an update to your ACL file then take a look at this example workflow: [.github/workflows/tailscale.yml](https://github.com/SimplyMinimal/tailscale-network-topology-mapper/blob/main/.github/workflows/tailscale.yml)

I am investigating making this itself a Github Action but for now this will accomplish the goal. In the meantime, to set this up do the following:
1. Copy `create-network-map.py` and `requirements.txt` into your repo at the root level.
3. Copy `.github/workflows/tailscale.yml` into your repo.
4. Whenever you make a new policy update the workflow will automatically commit a newly generated html file overwriting the previous one.