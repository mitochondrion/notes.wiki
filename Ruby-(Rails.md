### Private module methods
```ruby
module M
  def self.pub
    puts "pub!"
	self.priv
  end
  
  def self.priv
    puts "priv!"
  end
  
  class << self
    private :priv
  end
end
```

# Rails
## ActiveRecord Queries
```ruby
# Get all Things sorted by creation time
latest_things = Thing.where(some_column: "some value").sort_by(&:created_at)
```

# Gems
## Wavefile
https://wavefilegem.com/
### Generate descending saw tone
```ruby
require "wavefile"
include WaveFile

SAMPLE_RATE = 44100
FORMAT = Format.new(:mono, :float, SAMPLE_RATE)

def square(lambda, vol, duration_ms)
  num_cycles = (duration_ms/1000.0) * (SAMPLE_RATE / lambda)
  ([vol] * (lambda/2) + [-vol] * (lambda/2)) * num_cycles
end

Writer.new("/tmp/descending.wav", Format.new(:mono, :pcm_16, SAMPLE_RATE)) do |writer|
  for lambda in (1..1000)
    writer.write(Buffer.new(square(lambda, 0.1, 100), FORMAT))
  end
end
```