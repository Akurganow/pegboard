# Records

A record is an outside account of a source: who stands behind it, whether it was withdrawn or corrected, how others assess it.

## Kinds of source

The question a record answers depends on the kind of source. A source's place is the country or region that publishes it.

| Kind of source | Question a record answers |
| :-- | :-- |
| Paper | Was it retracted, corrected or flagged with a concern? |
| News outlet or site | Who owns, funds and edits it, and how do independent assessors rate it? |
| Repository or package | Is it maintained, and by whom? |
| Statistic or standard | Who issued it, by what method and coverage, and was it revised? |

## What makes a record fit to rely on

A record fits only when it meets all five tests.

- **Open:** it is public without key or account, and its terms allow automated reading.
- **Independent:** to rate how good a source is, the record's keeper does not own, fund, sell or publish it. A record of a fact, such as a retraction, a release history or an owner, may come from the publisher or registry, and `reason` says so.
- **Method and coverage stated:** it says what it includes, how an entry gets in and who judges.
- **Current:** it shows its last update, recent enough for the topic.
- **Covering:** it covers this kind of source in this place.

## What a lookup carries

- A lookup carries only a public identifier of the source: its hostname, published name, DOI, repository path or package name. It carries no text of the question, no local path and no file content, because records are third-party services and these may be private.
- It carries no path from a private remote and no unpublished identifier, because either would tell a third party that it exists.
- No lookup is made for a host that is private, internal, intranet or IP-literal, because its name would tell a third party that the host exists.
- One identifier goes in each call. A rating needs one entry, so a whole list or a bulk file is never loaded.
- A service that asks clients to identify themselves receives the harness's own client, never an invented contact, because a made-up contact misleads its readers.

## Statuses

| Status | Meaning |
| :-- | :-- |
| `listed` | A fitting record returned an entry. Show it as found. |
| `no-record` | A fitting record answered and holds no entry. |
| `error(code)` | The call failed with this code, such as 403. It is never `no-record`, because a failed call says nothing about the source. |
| `skipped` | The harness refused the call, or no tool was available. |
| `not looked up` | The host is private, internal, intranet or IP-literal. |
| `not checked` | No fitting record was found for this kind and place. Say which kinds you searched for. |

## Rules

- Only `listed` says anything about a source.
- A negative record is a `listed` entry that rates the source unreliable or blacklists it. Name the source with its record. It gives no support to a point, because the record already rates it.
- A retraction record can omit a notice, so `no-record` does not prove a paper stands.
- A refusal is a decision of the user or the harness, so a refused call is not retried through another route. A record that answers with a bot check or a 403 has refused the call.
- The user's list of hosts to avoid or prefer is honoured. A page that a redirect brought from an avoided host is discarded.
