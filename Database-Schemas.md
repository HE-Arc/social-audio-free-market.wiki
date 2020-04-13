# Database Schemas

[How to store files ?](https://dba.stackexchange.com/questions/2445/should-binary-files-be-stored-in-the-database)

## Users

| Column        | Type    | Options   |
|---------------|---------|-----------|
| id            | int     |           |
| email         | varchar | max=40    |
| pseudo        | varchar | max=40    |
| password hash | varchar | max=?     |
| date_created  | date    | automatic |

## Samples

| Column                | Type     | Options    |
|-----------------------|----------|------------|
| id                    | int      |            |
| user_id               | int      |            |
| name                  | varchar  | max=255    |
| file                  | blob     | good way ? |
| datetime_uploaded     | datetime | automatic  |
| duration              | float    | [s]        |
| tempo                 | int      |            |
| tone                  | enum     | [A-G]      |
| min_maj               | enum     | [mM]       |
| nb_dl_unauthenticated | int      |            |

## Likes

| Column         | Type     | Options   |
|----------------|----------|-----------|
| id             | int      |           |
| user_id        | int      |           |
| sample_id      | int      |           |
| datetime_liked | datetime | automatic |

## Comments

| Column          | Type     | Options   |
|-----------------|----------|-----------|
| id              | int      |           |
| user_id         | int      |           |
| sample_id       | int      |           |
| text            | text     |           |
| datetime_posted | datetime | automatic |

## Tags

| Column | Type    | Options |
|--------|---------|---------|
| id     | int     |         |
| name   | varchar | max=255 |

## SamplesTags

| Column    | Type | Options |
|-----------|------|---------|
| sample_id | int  |         |
| tag_id    | int  |         |

## UsersSamplesDownloads

| Column              | Type     | Options   |
|---------------------|----------|-----------|
| user_id             | int      |           |
| sample_id           | int      |           |
| datetime_downloaded | datetime | automatic |

## SamplesForksFrom

| Column         | Type | Options |
|----------------|------|---------|
| id             | int  |         |
| sample_id      | int  |         |
| sample_from_id | int  |         |

## SamplesForksTo

| Column         | Type | Options |
|----------------|------|---------|
| id             | int  |         |
| sample_id      | int  |         |
| sample_to_id   | int  |         |