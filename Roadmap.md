This is a brain dump of what methadone is about and where it's gonna go.

## Goal

Make it easy to write a robust, well-tested, simple command-line app

### Getting there

* Enable a canonical structure for a command-line app
* Make it easier to test-drive a command-line app than hack one up
* Make it easy to execute system commands in a fault-tolerant way

## Canonical structure

```Ruby
#!/usr/bin/env ruby 

require 'my_app'

main do |options,each,arg,declared|
  # main code
end

options do 
  on("-a","Some option") # => sets options[:a] to true if specified
  on("-f FILE","Some file") # => sets options[:f] to the file
  on("-v") do 
    # => do what you'd normally do with OptionParser
  end
end 

run
```

Here's how this would work:

* `main` - a block that's called by `run` to execute the main code
* `options` - very lightweight sugar that proxies to `OptionParser`.  We proxy `on` to do canonical things unless the developer wants to be fancy
* `run` - executes `main`, handles exceptions, and raises a `SystemExit` based on what happens

### `main`

This merely needs to hold the block given to it

### `options`

This requires some `class_eval` shenanigans so that `on` will work as advertised, as well as all the rest of the `OptionParser` API.

#### `on`

Something like this:

```Ruby
def on(*args,&block)
  if block
    opts.on(*args,&block)
  else
    opts.on(*args) do |argument|
      options[args[0].to_sym] = argument
    end
  end
end
```

### `run`

```Ruby
def run
  begin
    options.top.select { |o| o.desc.empty? }.each do |no_doc|
      warn "You didn't document #{no_doc.short}!"
    end
    options.parse!(ARGV)
    main_block.call(*ARGV)
  rescue
    raise SystemExit
  end
end
```

## Test-drive

We already have scaffolding that sets up unit tests and acceptance tests.  We also have some cucumber steps for an opinionated app.

Given the canonical structure, we want tests to help assert those things.  

```Ruby
require 'methadone/test'

def test_something
  call_main :options => opts, :args => args # => calls the main block
  assert_exited 4
  assert_stdout_contains "foo"
  assert_stderr_contains "bar"
end
```

Anything beyond this should be testable via normal means

## Execute system commands

We want the seamlessness of `FileUtils` but with more predictable error handling

`require`ing `methadone` will include a module that includes a series of proxies.

```Ruby
require 'methadone'

mkdir_p 'foo' # => proxy to FileUtils
sh 'ls -l'    # => proxy to Methadone
```

```Ruby
require 'methadone'

class MyApp
  def sh
    # My custom code
  end
end

proxies = [FileUtils,MyApp,Methadone]

mkdir_p 'foo' # => proxy to FileUtils
sh 'ls -l'    # => proxy to MyApp
```

All proxies will trap exceptions and cause the called method to return true or false, based on the exception that was caught, e.g.

```Ruby
def method_missing(method,*args)
  begin
    call_method(method,args)
    true
  rescue Exception => ex
    $exception = ex
    false
  end
end

rm_rf "/foo" or raise "Problem: #{$exception.message}"
```

Perhaps:

```Ruby
handle do |command,args,exception|
end

def handle(&block)
  @handler = block
end

def method_missing(method,*args)
  begin
    call_method(method,args)
    true
  rescue Exception => ex
    @handler.call(method,args,ex)
  end
end
```
