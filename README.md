# Aqueduct

Aqueduct is a Postgres-backed background job system for Rust: fast, durable,
transactional, and fully committed to the bit that queues should be named after
water infrastructure.

It is a Rust-flavored homage to the River style of queue: keep your application
data and job queue in the same database, insert jobs inside the same transaction
as the state changes that require them, and avoid waking up at 3 AM to debug a
message broker that got creative.

This repository currently contains only the README-shaped part of the dream.
The crate, docs, dashboard, benchmark victories, and tasteful conference talks
are left as exercises for the reader.

## Job args and workers

Jobs are described by argument types and processed by workers. Argument structs
use `serde` so Aqueduct can store them in Postgres as JSON without inventing a
new serialization format during a moment of weakness.

```rust
use aqueduct::{JobArgs, Kind};
use serde::{Deserialize, Serialize};

#[derive(Debug, Deserialize, Serialize)]
pub struct SortArgs {
    pub strings: Vec<String>,
}

impl JobArgs for SortArgs {
    const KIND: Kind = Kind::new("sort");
}
```

Workers implement async job logic. The job argument type tells Aqueduct which
payload shape belongs to the worker.

```rust
use aqueduct::{Job, Worker};

pub struct SortWorker;

#[aqueduct::async_trait]
impl Worker<SortArgs> for SortWorker {
    async fn work(&self, job: Job<SortArgs>) -> aqueduct::Result<()> {
        let mut strings = job.args.strings;
        strings.sort();

        println!("sorted strings: {strings:?}");
        Ok(())
    }
}
```

## Registering workers

Aqueduct identifies job types by their stable `KIND`. Workers are registered on
startup so the client knows what can be worked and what should be politely left
in the canal.

```rust
use aqueduct::Workers;

let workers = Workers::new()
    .add(SortWorker)
    .add(SendEmailWorker)
    .add(ReindexEverythingBecauseWhyNotWorker);
```

## Starting a client

An Aqueduct client inserts jobs, polls queues, performs maintenance, and tries
very hard to make Postgres look like the sensible default it was all along.

```rust
use aqueduct::{Aqueduct, Config, QueueConfig};

let client = Aqueduct::new(
    db_pool.clone(),
    Config {
        queues: [("default", QueueConfig { max_workers: 100 })].into(),
        workers,
        ..Config::default()
    },
)
.await?;

client.start().await?;
```

### Stopping

On shutdown, ask the client to stop fetching new work, then let active jobs
finish before the process disappears with all the dignity it can assemble.

```rust
let shutdown = async {
    tokio::signal::ctrl_c().await.expect("signal handler");
};

tokio::select! {
    result = client.run() => result?,
    _ = shutdown => {
        client.stop().await?;
    }
}

client.stopped().await;
```

Insert-only clients exist for services that enqueue jobs but should not process
them. This is useful for web servers, cron launchers, and any process whose
manager already has enough opinions.

## Inserting jobs

Insert jobs inside an existing database transaction to keep application writes
and background work in lockstep. If the transaction commits, the job appears. If
it rolls back, the job vanishes like it had excellent instincts.

```rust
let mut tx = db_pool.begin().await?;

create_playlist(&mut tx, user_id, playlist_name).await?;

client
    .insert_tx(
        &mut tx,
        SortArgs {
            strings: vec![
                "masonry".to_string(),
                "siphon".to_string(),
                "culvert".to_string(),
            ],
        },
        Default::default(),
    )
    .await?;

tx.commit().await?;
```

## Other entirely plausible features

- Batch insertion with Postgres `COPY FROM`, because one job at a time is how
  you get haunted by your own throughput graph.
- Multiple named queues with independent worker limits.
- Scheduled jobs, periodic jobs, cron jobs, and "I swear this only runs once"
  jobs.
- Unique jobs keyed by args, queue, state, or vibes.
- Automatic retries with backoff that starts reasonable and ends philosophical.
- Job cancellation, snoozing, subscriptions, metrics hooks, and test helpers.
- Transactional job completion for workflows that want one atomic ending.
- A web UI called Aqueduct Control, pending someone brave enough to align all
  those table columns.

## Cross-language enqueueing

Aqueduct would naturally support inserting jobs from other languages, then
working them in Rust for maximum ownership of the blame.

- Python: for data teams who need to pour work into the channel.
- Ruby: because every queue library eventually has to make peace with Ruby.
- Go: mostly to wave at River from across the watershed.

## Development

There is no development guide yet. Suggested opening ritual:

```sh
cargo new aqueduct
cd aqueduct
cargo add tokio serde sqlx async-trait
```

Then spend six months discovering that queue semantics are just distributed
systems wearing a small hat.

## Thank you

Aqueduct is a joke, but the inspiration is sincere. River's Postgres-first job
queue design is sharp, practical, and annoyingly easy to want in every language.

Thanks also to the many background job systems that taught us the sacred cycle:
enqueue, retry, panic, observe, dashboard, repeat.
