# blood-net — agent guide

Networking and protocol layers for Blood: HTTP server/client, MCP (Model Context Protocol) codec, and an OpenAI-compatible LLM protocol layer — one package, exported by module.

## Rules for AI agents using this package
- Namespace per module: `blood_net.<module>`. No imports; call qualified names.
- Zero dependencies. Minimum Blood version: 0.0.21 (tested 0.0.21 / 0.0.22, pre-alpha). Deterministic, no hidden state.
- Counter variables need types: `let i: i64 = 0` (else `untyped_literal`).
- String interpolation `"${expr}"`; no `+` concatenation, use `push`.
- Verify with `blood test` — inline tests are the specification.
- Install: `blood pkg add github:monikalnbo/blood-net@v0.1.0`.
- License APACHENC-1.0 source-available.

## Module index (find functions by module, then by name)
| `blood_net.http` | `http.blood` | 19 public items |
| `blood_net.mcp` | `mcp.blood` | 42 public items |
| `blood_net.llm` | `llm.blood` | 30 public items |

## Public API by module

### `blood_net.http`

- `pub struct BadRequest`
- `pub struct Header`
- `pub struct Request`
- `pub struct Response`
- `pub fn status_text(code: u64) -> str`
- `pub fn eq_ignore_case(a: str, b: str) -> bool`
- `pub fn Request.header(req: Request, name: str) -> Option<str>`
- `pub fn Response.header(res: Response, name: str) -> Option<str>`
- `pub fn parse_request(raw: str) -> Request fails { BadRequest }`
- `pub fn parse_response(raw: str) -> Response fails { BadRequest }`
- `pub fn Response.text(status: u64, body: str) -> Response`
- `pub fn Response.add_header(mut res: Response, name: str, value: str)`
- `pub fn Response.to_wire(res: Response) -> str`
- `pub fn build_request(method: str, path: str, host: str, body: str) -> str`
- `pub fn handle_request(req: Request) -> Response`
- `pub fn answer_one(move client: std.os.Fd) needs { std.sys.Net } fails { std.sys.IoError }`
- `pub fn serve(port: u16, max: u64) needs { std.sys.Net } fails { std.sys.IoError }`
- `pub fn get_local(port: u16, path: str) -> Response`
- `pub fn main() -> u8 needs { std.sys.Net, std.sys.Stdio, std.sys.Env }`

### `blood_net.mcp`

- `pub const PROTOCOL_VERSION: str = "2025-03-26"`
- `pub const PARSE_ERROR: i64 = -32700`
- `pub const INVALID_REQUEST: i64 = -32600`
- `pub const METHOD_NOT_FOUND: i64 = -32601`
- `pub const INVALID_PARAMS: i64 = -32602`
- `pub const INTERNAL_ERROR: i64 = -32603`
- `pub struct Message`
- `pub struct Tool`
- `pub struct Param`
- `pub struct Call`
- `pub struct CallResult`
- `pub fn quote_json(s: str) -> str`
- `pub fn extract_raw(json: str, key: str) -> Option<str>`
- `pub fn extract_string(json: str, key: str) -> Option<str>`
- `pub fn extract_int(json: str, key: str) -> Option<i64>`
- `pub fn extract_f64(json: str, key: str) -> Option<f64>`
- `pub fn extract_bool(json: str, key: str) -> Option<bool>`
- `pub fn array_elements(array_json: str) -> Vec<str>`
- `pub fn request(id: i64, method: str, params_json: str) -> str`
- `pub fn notification(method: str, params_json: str) -> str`
- `pub fn success_response(id: i64, result_json: str) -> str`
- `pub fn error_response(id: i64, code: i64, message: str) -> str`
- `pub fn error_response_null_id(code: i64, message: str) -> str`
- `pub fn parse_message(raw: str) -> Option<Message>`
- `pub fn Message.kind(msg: Message) -> str`
- `pub fn initialize_request(id: i64, client_name: str, client_version: str) -> str`
- `pub fn initialize_result(server_name: str, server_version: str) -> str`
- `pub fn initialize_response(id: i64, server_name: str, server_version: str) -> str`
- `pub fn initialized_notification() -> str`
- `pub fn tools_list_request(id: i64) -> str`
- `pub fn tool_schema(params: Vec<Param>) -> str`
- `pub fn tools_list_result(tools: Vec<Tool>) -> str`
- `pub fn tools_list_response(id: i64, tools: Vec<Tool>) -> str`
- `pub fn parse_tools_list(raw: str) -> Vec<Tool>`
- `pub fn tools_call_request(id: i64, tool_name: str, arguments_json: str) -> str`
- `pub fn parse_tools_call(raw: str) -> Option<Call>`
- `pub fn tool_text_result(text: str, is_error: bool) -> str`
- `pub fn tools_call_response(id: i64, text: str, is_error: bool) -> str`
- `pub fn parse_tool_result(raw: str) -> Option<CallResult>`
- `pub fn demo_tools() -> Vec<Tool>`
- `pub fn run_demo_tool(name: str, arguments_json: str) -> Option<str>`
- `pub fn handle_message(raw: str) -> str`

### `blood_net.llm`

- `pub const DEFAULT_BASE_URL: str = "https://api.openai.com"`
- `pub const CHAT_COMPLETIONS_PATH: str = "/v1/chat/completions"`
- `pub struct Message`
- `pub struct ChatOptions`
- `pub struct ToolDef`
- `pub struct ToolCall`
- `pub struct Usage`
- `pub struct Completion`
- `pub struct StreamChunk`
- `pub struct StreamResult`
- `pub struct ApiError`
- `pub fn quote_json(s: str) -> str`
- `pub fn extract_raw(json: str, key: str) -> Option<str>`
- `pub fn extract_string(json: str, key: str) -> Option<str>`
- `pub fn extract_int(json: str, key: str) -> Option<i64>`
- `pub fn array_elements(array_json: str) -> Vec<str>`
- `pub fn Message.new(role: str, content: str) -> Message`
- `pub fn Message.tool(tool_call_id: str, content: str) -> Message`
- `pub fn message_json(msg: Message) -> str`
- `pub fn messages_json(messages: Vec<Message>) -> str`
- `pub fn tool_def_json(tool: ToolDef) -> str`
- `pub fn chat_request(model: str, messages: Vec<Message>) -> str`
- `pub fn chat_request_with(model: str, messages: Vec<Message>, options: ChatOptions, tools: Vec<ToolDef>) -> str`
- `pub fn chat_completions_url(base: str) -> str`
- `pub fn Usage.zero() -> Usage`
- `pub fn Usage.add(a: Usage, b: Usage) -> Usage`
- `pub fn parse_completion(raw: str) -> Option<Completion>`
- `pub fn parse_error(raw: str) -> Option<ApiError>`
- `pub fn parse_sse_line(line: str) -> Option<StreamChunk>`
- `pub fn parse_stream(text: str) -> StreamResult`

