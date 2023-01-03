# CoreCoins by Ture Bentzin

The CoreCoinsAddon offers a clever way to manage multiple currencies and accounts on a Network.
You don't need to take care of manual synchronization or data distribution. All required data management is performed automatically via the [JuliGamesCore](https://github.com/JuliGames/JuliGamesCore/wiki).

## Installation

The Installation of CoreCoins is super intuitive and does not require any configuration or setup. The only thing you need to do is drag the JAR Archive into your plugins folder. Check out our [Maven repository](https://maven.juligames.net/#/juligames/net/juligames/core/addons/coins) to get access to the suitable JAR File. For Velocity Servers you simply download the Velocity Jar and for Paper Servers the Paper Jar! If you need any assistance or encounter any issues with your installation then feel free to open an Issue here on GitHub or write me an [email](mailto://bentzin@tdrstudios.de)!

_You need to run a Core on the Paper / Velocity Server you want to use CoreCoins on!_

## Creating and getting a Coin

First, you need to make sure that your code executes only if the CoreCoinsCore is ready. You can do this for example by adding depend. entries on Paper or Velocity. If you want to do that, then you can use the information below:

| Platform | Value             | Example Entry                                                       |
|----------|-------------------|---------------------------------------------------------------------|
| Paper    | PaperCoinsCore    | ```depend:   - PaperCoinsCore ```                                   |
| Velocity | velocitycoinscore | ```dependencies =  @Dependency (id =  "velocitycoinscore") ```      |

The next step is to make sure that you import the CoreCoinsAPI via Maven (or your desired way of dependency management)

```xml
<repository>
  <id>juligames-juligames</id>
  <name>Juligames Maven</name>
  <url>https://maven.juligames.net/juligames</url>
</repository>
```
```xml
<dependency>
  <groupId>net.juligames.core.addons.coins</groupId>
  <artifactId>CoreCoinsAPI</artifactId>
  <version>desired version</version>
</dependency>
```

Now you are ready to use the CoinsAPI and create your first Coin!

To create (or get one if already created) execute the following code:

```java
        Coin coin = CoreCoinsAPI.get().getCoin("Your Coin Name", "Description for your Coin");
```
You can also use the shorter method without a description:
```java
        Coin coin = CoreCoinsAPI.get().getCoin("Your Coin Name");
```
In the case that you created a Coin with a description and the same name earlier then the second method will provide you with a Coin that can provide this description to you! (So you don't need to enter the description every time you want to get your Coin)!

## Creating an Account





