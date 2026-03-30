# Jawaban

## 2. Sebuah external service sering:  
• Timeout  
• Return HTTP 500  
• Kadang lambat tapi berhasil

**a) Dalam kondisi apa retry tidak boleh dilakukan?**  
Retry tidak boleh dilakukan ketika:
- Error bersifat **non-transient** (misalnya validation error, HTTP 400)
- Operasi **tidak idempotent** (misalnya create tanpa idempotency key → bisa menyebabkan duplikasi)
- Sudah melewati **timeout global / SLA**
- Service downstream sedang overload (retry malah memperparah)

**b) Apa perbedaan retry dan circuit breaker?**
- **Retry**: mencoba ulang request yang gagal dalam waktu tertentu
- **Circuit Breaker**: menghentikan request sementara jika kegagalan sudah melewati threshold

**c) Apa risiko retry tanpa jitter atau backoff?**
- Terjadi **thundering herd problem** kondisi di mana banyak client atau thread melakukan request secara bersamaan ke resource yang sama
- Lonjakan traffic bersamaan memperparah overload
- Bisa menyebabkan cascading failure di sistem, kondisi ketika satu kegagalan kecil di sistem memicu kegagalan berantai ke komponen lain, sampai akhirnya seluruh sistem bisa ikut down

---

## 3. Sistem terdiri dari 8 microservice.  
User melaporkan: “data saya hilang”, tetapi tidak ada error di log.

**a) Informasi minimum apa yang wajib ada di setiap log?**
- Timestamp
- TraceId / CorrelationId
- Service name
- Endpoint / action
- Request & response status
- Error message

**b) Bagaimana cara menelusuri satu request dari awal sampai akhir?**
- Gunakan **TraceId / CorrelationId**
- Propagasi ID tersebut di setiap service (via header, misalnya `X-Trace-Id`)
- Gunakan tools seperti distributed tracing (Zipkin, Jaeger)

**c) Apa dampak jika traceId tidak konsisten antar service?**
- Tidak bisa tracing end-to-end
- Debugging jadi sulit

---

## 4. Kamu menggunakan message broker (Kafka / RabbitMQ) untuk event:  
• CustomerUpdated
Kondisi:  
• Ordering event penting  
• Duplicate event tidak bisa dihindari

**a) Bagaimana memastikan consumer bersifat idempotent?**
- Gunakan **idempotency key** (misalnya eventId)
- Simpan event yang sudah diproses (deduplication store)

**b) Apakah ordering dijamin oleh broker atau consumer?**
- ordering dijamin **per partition** Kafka menjamin pesan dalam partition yang sama akan di-deliver sesuai urutan produce
- Consumer tetap harus handle kemungkinan out-of-order, jaga ordering dengan state machine validation

**c) Apa dampaknya jika ordering tidak terjaga?**
- Data menjadi tidak konsisten
- State bisa corrupt (contoh: update lama menimpa update baru)
- Business logic error

---

## 5. Sebuah service memiliki traffic tinggi dan query database mahal.

**a) Kapan cache harus di-invalidate?**
- Saat data berubah (write/update/delete)
- Berdasarkan TTL (time-based expiration)
- Event-driven invalidation (misalnya dari message broker)

**b) Apakah cache boleh dijadikan source of truth?**  
- Tidak, cache hanya sebagai **performance optimization**, bukan sumber data utama

**c) Bagaimana mencegah cache stampede?**
- Gunakan **locking / mutex**
- Implementasi **request coalescing**
- Tambahkan **random TTL (jitter)**

---

## 6. Komunikasi antar microservice menggunakan HTTP.

**a) Apakah penggunaan API key sudah cukup?**  
- Tidak cukup, API key mudah bocor dan tidak memiliki mekanisme rotasi & identitas kuat.

**b) Bagaimana mencegah service palsu mengakses API internal?**
- Gunakan **service-to-service authentication** (OAuth2)
- Batasi akses via network (firewall)

**c) Apa risiko penggunaan JWT tanpa expiry pendek untuk komunikasi internal?**
- Token bisa disalahgunakan jika bocor
- Tidak bisa revoke dengan cepat
- Risiko akses ilegal jangka panjang

---