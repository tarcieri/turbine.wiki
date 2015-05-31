Turbine includes some bundled rake tasks and helpers that can be used to install and launch Kafka and Zookeeper in your local development environment or in your integration tests.

## Rake Tasks

These rake tasks can be used to download and launch Kafka and Zookeeper:

```ruby
require "turbine/rake_tasks"
```

**Source:** https://github.com/tarcieri/turbine/blob/master/lib/turbine/rake_tasks.rb

## Kafka Helper

The `Turbine::KafkaHelper` module provides a set of helper methods that can be used with Kafka as installed by the Turbine rake tasks:

```ruby
require "turbine/kafka_helper
```

**Source:** https://github.com/tarcieri/turbine/blob/master/lib/turbine/kafka_helper.rb