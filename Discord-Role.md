Roles are represented as a DiscordRole struct. The permissions are stored in a bit field.

```swift
public struct DiscordRole {
	public let id: String

	public var color: Int
	public var hoist: Bool
	public var managed: Bool
	public var mentionable: Bool
	public var name: String
	public var permissions: Int
	public var position: Int
}
```
