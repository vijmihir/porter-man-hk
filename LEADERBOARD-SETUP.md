# Online leaderboard and live races

Both are optional and use one free Supabase project (about 5 minutes).

1. Sign up at [supabase.com](https://supabase.com) and create a project.
2. Open **SQL Editor → New query**, paste this and press **Run**:

```sql
create table public.scores (
  id bigint generated always as identity primary key,
  day int not null,
  mode text not null check (mode in ('daily','free')),
  name text not null check (char_length(name) between 1 and 16),
  score int not null check (score between 0 and 100000),
  created_at timestamptz not null default now()
);
create index scores_board on public.scores (mode, day, score desc);
alter table public.scores enable row level security;
create policy "anyone can read" on public.scores for select using (true);
create policy "anyone can add"  on public.scores for insert with check (true);
```

3. Open **Settings → API** and copy the **Project URL** and the **anon public** key.
4. Paste them into `leaderboard-config.js` and commit.

Live races use Supabase Realtime broadcast, which is on by default. If races don't connect, open **Project Settings → Realtime** and allow public channels.

Scores are trusted as sent (there's no anti-cheat). Delete a bad score in **Table Editor → scores**.
