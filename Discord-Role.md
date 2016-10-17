Roles are represented as a DiscordRole struct. The permissions are stored in a bit field.

```swift
public struct DiscordRole {
	public let color: Int
	public let hoist: Bool
	public let id: String
	public let managed: Bool
	public let mentionable: Bool
	public let name: String
	public let permissions: Int
	public let position: Int
}
```
