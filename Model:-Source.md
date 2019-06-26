The `Source` model always represents one single source file in a package container.

**Class Name:** `OpenBuildServiceAPI::Source`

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