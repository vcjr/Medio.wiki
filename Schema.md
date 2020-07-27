# Postgres Database Schema

## Users
| column name | data type | details |
|-	          |-	      |-	    |
| id| integer | primary key, not null |
| email | string | indexed, not null, unique |
| name | string | indexed, not null, unique |
| short_bio | string |   | 
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Stories
| column name | data type | details |
|-	          |-	      |-	    |
| id| integer | primary key, not null |
| author_id | integer | not null, indexed |
| title | text | not null |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Responses (polymorphic)
| column name | data type | details |
|-	          |-	      |-	    |
| id| integer | primary key, not null |
| responseable_id | integer | not null, indexed |
| responseable_type | integer | not null, indexed |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Applauses (polymorphic)
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| applauseble_type | varchar | not null |
| applauseble_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Bookmark
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| user_id | integer | not null |
| story_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Highlights
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| user_id | integer | not null |
| story_id | integer | not null |
| text | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Follows
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| current_user_id | integer | not null |
| author_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |