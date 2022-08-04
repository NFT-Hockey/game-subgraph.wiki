### **AvailableGames**

pub fn start_game(&mut self, opponent_id: AccountId, referrer_id: Option<AccountId>) -> GameId;

referrer_id сейчас не используем.

type GameId = u64;

Log: {"game_id": game_id, "account_id": account_id, "opponent_id": opponent_id}

For example: {"game_id": 54, "account_id": parh.testnet, "opponent_id": nft.testnet}

### **Generate event**

pub fn generate_event(&mut self, game_id: GameId);

Logs:

1) Generated event:

Log: 

pub struct Event {

    pub(crate) player_with_puck: Option<(UserId, TokenId)>,

    pub(crate) action: ActionTypes,

    pub(crate) zone_number: i8,

    pub(crate) time: Timestamp,

    pub(crate) user1: UserInfo,

    pub(crate) user2: UserInfo,

}

2) Stop game(The game to be removed from the list of available games):

Log: game_id

For example: 54

3) Reward:

Log: (game_id, (winner_id, winner_reward))

For example: (54, ("parh.testnet", "1000000000000000000000000"))


