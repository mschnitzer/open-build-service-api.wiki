The `Source` model always represents one single source file in a package container.

**Class Name:** `OpenBuildServiceAPI::Source`

### Instance Attributes:

* `name` (String): the name of that source file
* `md5_hash` (String): the md5 hash of that source file
* `size` (Filesize): the file size of that source file
* `updated_at` (Time): the last modified date of that source file

### Relations

* `package` ([OpenBuildServiceAPI::Package](https://github.com/mschnitzer/open-build-service-api/wiki/Model:-Package)): A relation to the package that owns this source file

### Instance Method: `#to_s`

Converts an instance of `OpenBuildServiceAPI::Source` into a string. The return value is always the name of the source file.

**Return Value:** `String`

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')
puts "Source file name: #{package.sources.find('rubygem-passenger.spec')}"
```

### Instance Method: `#content`

Fetches the content of the source and returns it.

**Return Value:** `String`

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')
puts package.sources.find('rubygem-passenger.spec').content
```

### Instance Method: `#delete!`

Deletes the current source file from the remote API server.

**Return Value:** `Boolean` (true)

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')
package.sources.find('rubygem-passenger.spec').delete!
```

### Instance Method: `#reload!`

Marks this source package for reloading its information. It will reload the information on demand and not directly when calling this function.

**Return Value:** `Boolean` (true)

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')

# this example demonstrates that a reload makes sense after a while as the meta information for example might have changed in between on the Build Service.

puts "current meta:"
puts package.meta(no_parse: true)

sleep 1800

puts "uh maybe the meta has changed since the last time?"
package.reload!

puts "current meta:"
puts package.meta(no_parse: true)
```