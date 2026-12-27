# Online Versus Games

Bachelor's degree project. A website to play small 1v1 games online, with accounts, friends, a chat and a shop.

## Contributors

- MARTIAL Lucien
- COEFFIC-QABALI Riwan
- HIRTZ Flavien

## Games

### Disc War

Throw the disc at the other player, and dash or use your shield to survive. The first to three points wins.

![Disc War](images/disc-war.gif)

### Tag War

One player has to leave the room, the other has to catch them. Then the roles are swapped.

![Tag War](images/tag-war.gif)

## Website

Players have an account with a profile and their game history. They can add friends, join a queue to play, talk after a game, and buy skins in the shop with the coins they win.

<img src="images/queue.gif" height="185" alt="Queue"> <img src="images/chat.gif" height="185" alt="Chat">
<img src="images/profile.gif" height="185" alt="Profile"> <img src="images/history.gif" height="185" alt="History">
<img src="images/friends.gif" height="185" alt="Friends"> <img src="images/shop.gif" height="185" alt="Shop">

## Network

- **Authoritative server**: the game runs on the server and players only send their inputs, to avoid cheating.
- **Deterministic simulation**: the server and the client share the same game engine, with a fixed time step, so the same inputs give the same result.
- **Client-side prediction**: in Disc War, the client plays your inputs directly, without waiting for the server.
- **Reconciliation**: when the server state arrives, the client goes back to it, replays the inputs the server didn't have yet, and smooths the difference.

## Dev

First install all the packages in the server and client.

```
npm run setup
```

Then, start the server and client instance in parallel.

```bash
npm run dev # in root
npm run dev # in client
```

To run the server tests.

```
npm run test
```

## Custom Game

### Database

Firstly, a game room must be created.

```ts
class CustomGame extends GameRoom<CustomGameState, CustomGameEngine, CustomGameStats> {
  onCreate(params: GameParams<CustomGameEngine, DiscWarStats>) {
    super.onCreate(params);
    ..
  }

  async onEndGame() { .. }
  onJoin(client: Client) { .. }
  onLeave(client: Client, constended: boolean) { .. }
  update(dt: number) { .. }
}
```

Then, we initialize a database object for user game history and profile.

```ts
// in user section of  database.ts
class Database {
  ..
  customGame: DatabaseGame<CustomGameStats>;
  async add_games() {
    this.customGame = new DatabaseGame(this.database, "games-collection-name", 
      "profiles-collection-name");
    this.customGames.push(this.customGame);
  }
  ..
}
```

Finally, we register the room.

```ts
// in index.ts
gameServer.define("custom-game", CustomGame, {
  dbCreateGame: db.customGame.createGame.bind(db.customGame),
  dbGetProfile: db.customGame.getProfile.bind(db.customGame),
  dbUpdateProfile: db.customGame.updateProfile.bind(db.customGame),
  dbGetUserShop: db.getUserShop.bind(db),
  dbAddCoins: db.addCoins.bind(db),
  engine: CustomGameEngine,
});
```
