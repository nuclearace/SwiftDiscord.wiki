Discord Guild Members are represented as a DiscordGuildMember struct.

```swift
public struct DiscordGuildMember {
	public let user: DiscordUser
	public let joinedAt: Date

	public var deaf: Bool
	public var mute: Bool
	public var nick: String?
	public var roles: [String]
}
```