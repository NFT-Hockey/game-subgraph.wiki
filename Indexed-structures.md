### **AvailableGames**


```rust
pub fn start_game(&mut self, opponent_id: AccountId, referrer_id: Option<AccountId>) -> GameId;
```

referrer_id сейчас не используем.

type GameId = u64;

Log: 
```
{"game": Game, "game_id": game_id(int), "account_id": "<account_id>", "opponent_id": "<opponent_id>"}
```

For example: 
```json
{"game_id": 54, "account_id": "parh.testnet", "opponent_id": "nft.testnet"}
```


```rust
pub struct Game {
    pub(crate) user1: UserInfo,
    pub(crate) user2: UserInfo,
    pub(crate) reward: TokenBalance,
    pub(crate) winner_index: Option<usize>,
    pub(crate) last_event_generation_time: Timestamp,
    pub(crate) player_with_puck: Option<(UserId, TokenId)>,
    pub(crate) zone_number: i8,
    pub(crate) turns: u128,
    pub(crate) last_action: ActionTypes,
}
```

### **Generate event**

```rust
pub fn generate_event(&mut self, game_id: GameId)
```

Log:

`{"generated_event": Event | null, "stop_game": game_id(int) | null, "winner_id": winner_id(String) | null, "reward": String | null}`

Examples: 
- `{"generated_event": {...}, "stop_game": 54, "winner_id": "parh.testnet", "reward": "1000000000000000000000000"}`
- `{"generated_event": {...}, "stop_game": null, "winner_id": null, "reward": "2000000000000000000000000"}`

```rust
pub struct Event {

    pub(crate) player_with_puck: Option<(UserId, TokenId)>,

    pub(crate) action: ActionTypes,

    pub(crate) zone_number: i8,

    pub(crate) time: Timestamp,

    pub(crate) user1: UserInfo,

    pub(crate) user2: UserInfo,

}
```



