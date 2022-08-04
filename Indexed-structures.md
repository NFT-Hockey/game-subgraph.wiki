**AvailableGames**

pub fn start_game(&mut self, opponent_id: AccountId, referrer_id: Option<AccountId>) -> GameId
referrer_id сейчас не используем.

type GameId = u64;