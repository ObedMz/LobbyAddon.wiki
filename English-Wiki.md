# LobbyAddon

LobbyAddon is a spigot plugin that use [Lobby System](https://github.com/ObedMz/LobbySystem) to teleport the player through the Network using a custom command in the spigot server.

## Use

 This Addon was created with the purpose that the players can go to the lobbys of the network in differents ways,
  like clicking on a text, clicking on a bed or whatever comes to your mind!
 
 ## How to use
 
### Command

With this plugin you can customize the spigot command, the aliases and the permission of this.
You can check the config file to do this.

```yml
config:
  lobby:
    ##Enable the Command
    enable: true
    ##Player command
    command: "vlobby"
    permission: "vlobby.use"
    message:
      sucess: ""
      denied: "&cYou dont have permissions to do this."

```
Now you can start your server and it will register the command automatically, and when the player execute this command, it will be teleport the other lobby on the network.


### API
If you are a developer and you want to add this plugin inside your own code to teleport players by the way you want, you can add this plugin as a dependency.

### Example
```java
@EventHandler
public void BedInteract(PlayerInteractEvent e) {
   if(e.getItemInHand().getType() == Material.BED) {
    LobbyAddon.getInstance().LobbyTP(e.getPlayer());
   }

}

```

### Note:
- You need to install [Lobby System](https://github.com/ObedMz/LobbySystem) in your BungeeCord server.
- Remmenber to add this addon as a dependency into the plugin.yml of your plugin.
```yml
depend: [LobbyAddon]

```



