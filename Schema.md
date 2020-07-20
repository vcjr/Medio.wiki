# Postgres Database Schema

## Users
| column name | data type | details |
|-	          |-	      |-	    |
| id| integer | primary key, not null |
| email | string | indexed, not null, unique |
| username | string | indexed, not null, unique |
| short_bio | string |   | 
| paid_member | boolean | not null |
| story_count | integer | not null |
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

## Responses
| column name | data type | details |
|-	          |-	      |-	    |
| id| integer | primary key, not null |
| author_id | integer | not null, indexed |
| story_id | integer | not null |
| body | text | not null |

## Applause (polymorphic)
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| applause_type | varchar | not null |
| resource_id | integer | not null |
| count | integer | |

## Save Stories
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| user_id | integer | not null |
| story_id | integer | not null |
| applause_type | varchar | not null |
| resource_id | integer | not null |

## Highlights
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| user_id | integer | not null |
| story_id | integer | not null |
| text | string | not null|

## Follows
| column name | data type | details |
|-	          |-	      |-	    |
| id | integer | primary key, not null |
| current_user_id | integer | not null |
| author_id | integer | not null |


