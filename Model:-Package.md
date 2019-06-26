The `Package` model represents a source package container on the remote API server.

**Class Name:** `OpenBuildServiceAPI::Package`

### Instance Attributes:

* `name` (String): the name of that source package container
* `project` ([OpenBuildServiceAPI::Project](https://github.com/mschnitzer/open-build-service-api/wiki/Model:-Project)): A relation to the project that owns this source package container

### Instance Method: `#to_s`

Converts an instance of `OpenBuildServiceAPI::Package` into a string. The return value is always the name of the source package container.

**Return Value:** `String`

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')
puts "Source package name: #{package}"
```

### Instance Method: `#title`

Returns the defined title of this source package container. The title is defined in the source container's meta file.

**Return Value:** `String`

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')
puts "Package title: #{package.title}"
```
### Instance Method: `#title=(value)`

Sets a new title on this source package container. The new title has to be saved by calling the method `#save!` afterwards on the package container, otherwise the change will remain locally.

**Return Value:** `String` (the new title)

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')

package.title = "this is my new title"
package.save!

puts "New package title: #{package.title}"
```

### Instance Method: `#description`

Returns the defined description of this source package container. The description is defined in the source container's meta file.

**Return Value:** `String`

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')
puts "Package description: #{package.description}"
```
### Instance Method: `#description=(value)`

Sets a new description on this source package container. The new description has to be saved by calling the method `#save!` afterwards on the package container, otherwise the change will remain locally.

**Return Value:** `String` (the new description)

**Example:**

```ruby
project = obs_api.project.find!('home:mschnitzer')
package = project.packages.find!('rubygem-passenger')

package.description = "this is my new description"
package.save!

puts "New package description: #{package.description}"
```