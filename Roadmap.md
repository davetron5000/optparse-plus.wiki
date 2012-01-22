The 1.0 Milestone: https://github.com/davetron5000/methadone/issues?milestone=1&state=open is more official than this.

This is a brain dump of what methadone is about and where it's gonna go.

## Goal

Make it easy to write a robust, well-tested, simple command-line app

* Enable a canonical structure for a command-line app
* Make it easier to test-drive a command-line app than hack one up
* Make it easy to execute system commands in a fault-tolerant way

## Canonical structure

```Ruby
#!/usr/bin/env ruby 

require 'my_app'

main do |each,arg,declared|
  # main code
end

on("-a","Some option") # => sets options[:a] to true if specified
on("-f FILE","Some file") # => sets options[:f] to the file
on("-v") do 
  # => do what you'd normally do with OptionParser
end

arg :some_arg
arg :files, :many

go!
```

Here's how this would work:

* `main` - a block that's called by `run` to execute the main code
* `options` - very lightweight sugar that proxies to `OptionParser`.  We proxy `on` to do canonical things unless the developer wants to be fancy
* `go!` - executes `main`, handles exceptions, and raises a `SystemExit` based on what happens

### `main`

See [the implementation](https://github.com/davetron5000/methadone/blob/master/lib/methadone/main.rb#L41)

### `on`

See [the implementation](https://github.com/davetron5000/methadone/blob/master/lib/methadone/main.rb#L144)

### `go!`

See [the implementation](https://github.com/davetron5000/methadone/blob/master/lib/methadone/main.rb#L51)

### Scaffolding/Generation

[Done](https://github.com/davetron5000/methadone/blob/master/bin/methadone)

## Test-drive

~~We already have [scaffolding that sets up unit tests and acceptance tests](https://github.com/davetron5000/methadone/blob/master/bin/methadone).  We also have some [cucumber steps for an opinionated app](https://github.com/davetron5000/methadone/blob/master/lib/methadone/cucumber.rb).~~

~~Given the canonical structure, we want tests to help assert those things.~~

```Ruby
require 'methadone/test'

def test_something
  call_main :options => opts, :args => args # => calls the main block
  assert_exited 4
  assert_stdout_contains "foo"
  assert_stderr_contains "bar"
end
```

~~Anything beyond this should be testable via normal means~~

The only things in the executable should be the UI and calling out to unit-tested code, so I think Aruba etc. can cover this stuff.  So, what's proposed here isn't needed.

## Execute system commands

We want the seamlessness of `FileUtils` but with more predictable error handling

### A nicer `sh`

We want a fluent interface to running commands, similar to `%x[]`, however we want to make error handling and logging more
transparent.  In general:

* A failed external command should have its `stdout` logged to INFO and its `stderr` logged to ERROR
* A successful external command should have its `stdout` logged to DEBUG and its `stderr` logged to WARN
* We want to make it easy to access these streams in place of, or in addition to, logging

```Ruby
sh "some_command" # => runs some_command
                  #    if nonzero -> log appropriately and then continue
                  #    if zero    -> log appropriately and continute
                  #    returns exit code

sh! "some_command" # => runs some_command
                   #    if nonzero -> log appropriately and then raise
                   #    if zero    -> log appropriately and continute
                   #    returns 0

desc "Trying to scp stuff to the dev server"
sh "scp /tmp/files dev:/tmp/files" # => runs the command
                                   # if fails, raise includes the "desc" message

sh "some_command" do |stdout|
  # => runs some_command
  # => if nonzero log appropriately, skip this block (raise if sh! form)
  # => if zero log stderr, pass stdout to this block
end
# sets $!

sh "some_command" do |stdout,stderr,status|
  # => No automatic stuff; does what Open3.capture3 does
end

sh "some_command|" do |stdout_io|
  # => runs some_command
  # => stream stdout via `stdout`
  #    (not sure how possible this is or how to handle exceptions)
end
```

### `FileUtils` and the like

`require`ing `methadone` will include a module that includes a series of proxies.

```Ruby
require 'methadone'

mkdir_p 'foo' # => proxy to FileUtils
sh 'ls -l'    # => proxy to Methadone
```

Or, we get crazy:

```Ruby
mkdir_p 'foo' # => proxy to FileUtils
git :checkout, "-b", "my-new-branch" # => method_missing's this into sh "git checkout -b my-new-branch"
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
    $returned = call_method(method,args)
    true
  rescue Exception => ex
    $exception = ex
    false
  end
end

rm_rf "/foo" or raise "Problem: #{$exception.message}"
puts $returned
```

It's somewhat cheesy to rely on global variables, but the tradeoff might be worth it.  I suppose we could provide an API for accessing them:

```Ruby
rm_rf "/foo" or problem "While removing /foo {{message}}"
# => problem uses its argument and $exception to raise
#    an exception just as above
```

Another option is return a data structure instead of true/false

```Ruby
ret_val = rm_rf("/foo").or_raise { |ex| "While removing /foo: #{ex.message}" }

def method_missing(method,*args)
  begin
    CLISuccess.new(call_method(method,args))
  rescue Exception => ex
    CLIError.new(ex)
  end
end

class CLISuccess
  def initialize(return_value);
    @return_value;
  end
  def or_raise
    @return_value
  end
end

class CLIError
  def initialize(exception);
    @exception = exception
  end

  def or_raise
    if block_given?
      raise yield @exception   
    else
      raise @exception
    end
  end
end
```

The problem with this approach is that you mustuse `or_raise`; otherwise you get a `CLISuccess` method returned to you, which might not be what you expect.

Of course, in general, we don't care about these return values, so maybe it's no big deal.  We could certainly enhance `CLISuccess` to be composed of (or extend) `Process::Status`.

For more generalized error handling, we could:

```Ruby
on_error do |command,args,exception|
  # Generalized error handling here
end

def handle(&block)
  @handler = block
end

def method_missing(method,*args)
  begin
    CLISuccess.new(call_method(method,args))
  rescue Exception => ex
    @handler.call(method,*args,ex) if @handler
    CLIError.new(ex)
  end
end
```


## How to get there

1. ~~Get the canonical structure stuff in place~~
2. Testing support
3. Simplified external command execution
4. `FileUtils` proxying stuff
