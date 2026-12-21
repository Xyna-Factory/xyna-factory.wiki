* Component: xyna-factory/modues/xint/mcp/protocol
* Inactive in: 11.2.0.0
* Active in:
* Description: The member variable for a tool (xint.mcp.schema.Tool) title was incorrectly named titel instead. Implementers should move to the new, correct member. While this breaking change is in effect, the McpServer will return the contents of the new member and fall back to the old one if that is not set.