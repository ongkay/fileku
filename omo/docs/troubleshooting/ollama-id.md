# Troubleshooting Ollama

## Masalah Streaming: Error JSON Parse

### Masalah

Saat memakai Ollama sebagai provider dengan agent oh-my-openagent, kamu mungkin menemukan:

```text
JSON Parse error: Unexpected EOF
```

Ini terjadi saat agent mencoba memanggil tool (misalnya agent `explore` memakai `mcp_grep_search`).

### Akar Masalah

Ollama mengembalikan **NDJSON** (newline-delimited JSON) ketika `stream: true` dipakai dalam request API:

```json
{"message":{"tool_calls":[{"function":{"name":"read","arguments":{"filePath":"README.md"}}}]}, "done":false}
{"message":{"content":""}, "done":true}
```

Claude Code SDK mengharapkan satu objek JSON, bukan beberapa baris NDJSON, sehingga muncul error parse.

**Kenapa ini terjadi:**
- **Ollama API**: Secara desain mengembalikan streaming response sebagai NDJSON
- **Claude Code SDK**: Tidak menangani NDJSON dengan benar untuk pemanggilan tool
- **oh-my-openagent**: Hanya meneruskan perilaku SDK (tidak bisa memperbaikinya di lapisan ini)

## Solusi

### Opsi 1: Nonaktifkan Streaming (Direkomendasikan)

Konfigurasikan provider Ollama kamu agar memakai `stream: false`:

```json
{
  "provider": "ollama",
  "model": "qwen3-coder",
  "stream": false
}
```

**Kelebihan:**
- Langsung berfungsi
- Tidak perlu ubah kode
- Konfigurasi sederhana

**Kekurangan:**
- Respons sedikit lebih lambat (tanpa streaming)
- Umpan balik interaktif lebih sedikit

### Opsi 2: Pakai Hanya Agent Non-Tool

Jika kamu butuh streaming, hindari agent yang memakai tool:

- **Aman**: Generasi teks sederhana, tugas tanpa tool
- **Bermasalah**: Agent apa pun yang memakai pemanggilan tool (explore, librarian, dll)

### Opsi 3: Tunggu Perbaikan SDK

Perbaikan yang benar membutuhkan Claude Code SDK untuk:

1. Mendeteksi respons NDJSON
2. Mem-parse setiap baris secara terpisah
3. Menggabungkan `tool_calls` dari beberapa baris
4. Mengembalikan satu respons gabungan

**Tracking**: https://github.com/code-yeongyu/oh-my-openagent/issues/1124

## Implementasi Workaround

Sampai SDK diperbaiki, berikut cara mengimplementasikan parsing NDJSON (untuk maintainer SDK):

```typescript
async function parseOllamaStreamResponse(response: string): Promise<object> {
  const lines = response.split('\n').filter(line => line.trim());
  const mergedMessage = { tool_calls: [] };

  for (const line of lines) {
    try {
      const json = JSON.parse(line);
      if (json.message?.tool_calls) {
        mergedMessage.tool_calls.push(...json.message.tool_calls);
      }
      if (json.message?.content) {
        mergedMessage.content = json.message.content;
      }
    } catch (e) {
      // Lewati baris yang tidak valid
      console.warn('Skipping malformed NDJSON line:', line);
    }
  }

  return mergedMessage;
}
```

## Testing

Untuk memverifikasi fix bekerja:

```bash
# Uji dengan curl (harus bekerja dengan stream: false)
curl -s http://localhost:11434/api/chat \
  -d '{
    "model": "qwen3-coder",
    "messages": [{"role": "user", "content": "Read file README.md"}],
    "stream": false,
    "tools": [{"type": "function", "function": {"name": "read", "description": "Read a file", "parameters": {"type": "object", "properties": {"filePath": {"type": "string"}}, "required": ["filePath"]}}}]
  }'
```

## Issue Terkait

- **oh-my-openagent**: https://github.com/code-yeongyu/oh-my-openagent/issues/1124
- **Ollama API Docs**: https://github.com/ollama/ollama/blob/main/docs/api.md

## Minta Bantuan

Kalau kamu mengalami masalah ini:

1. Cek konfigurasi provider Ollama kamu
2. Set `stream: false` sebagai workaround
3. Laporkan error tambahan ke issue tracker
4. Berikan konfigurasi kamu (tanpa secrets) untuk debugging
