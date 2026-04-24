# 다이어그램
<img width="708" height="774" alt="image" src="https://github.com/user-attachments/assets/ac3a72b4-c1bd-46dd-a86f-ee80a9a38dde" />

#SQL
``` SQL
Table users {
  id uuid [primary key]
  nickname varchar [unique]
  avatar_url string
  created_at now
}

Table user_stats{
  id integer [pk]
  user_id uuid [unique, ref: - users.id]
  total_games integer
  wins integer
  wpm integer
  avg_rank integer
  best_rank integer
  recent_rank integer
  world_rank integer
  accuracy integer
  top_percentile integer
  total_play_count integer
  avg_word_count integer
  recent_word_count integer
  total_word_count integer
  updated_at integer
}

Table refresh_tokens{
  id integer [primary key]
  user_id uuid [unique, ref: - users.id]
  token hash
  expires_at datetime
  created_at now
}

table games{
  id integer [primary key]
  status boolean
  started_at varchar
  ended_at varchar
  total_players varchar
  winner_user_id text
}

table participants{
  id integer [primary key]
  game_id integer [unique, ref: - games.id]
  user_id integer [unique, ref: - users.id]
  final_rank integer
  is_winner boolean
  is_suvived boolean
  wpm integer
  accuracy integer
  created_at date
}
```