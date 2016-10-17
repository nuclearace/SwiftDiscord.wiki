Guild Emoji's are represented as a DiscordEmoji struct.

```swift
public struct DiscordEmoji {
	public let id: String
	public let managed: Bool
	public let name: String
	public let requireColons: Bool
	public let roles: [String]
}
```