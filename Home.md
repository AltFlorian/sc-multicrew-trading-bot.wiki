# Run Discord bot with Docker (_+ Portainer_)

## prerequisites
* You need a Discord Application (https://discord.com/developers/applications) with a Bot.
* You need to invite the Bot to your Discord Server.
* You need the Bot TOKEN

## Setup
1. Open your Portainer Web UI.
2. Go to "_Containers_" and click on "_+ Add container_".
![docker-portainer1](https://user-images.githubusercontent.com/85069630/210251371-46c4287a-ae8b-4818-a600-9543a5837ab9.PNG)
3. Give the container a name.
4. Use the image "**florianalt/sc-multicrew-trading-bot:latest**"
5. Under "_Advanced container settings_" click on the Tab "_ENV_".
![docker-portainer2](https://user-images.githubusercontent.com/85069630/210251463-fbf69815-3294-4379-adee-459dd8de9b3e.PNG)
6. Click on "+ Add an environment variable" and use the name "**TOKEN**" and paste your Discord API Token as the value.
7. Now click on "_Deploy the container_" and have fun.