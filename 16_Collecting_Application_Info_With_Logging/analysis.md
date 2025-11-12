# Tutorial 16: Mengumpulkan Informasi Aplikasi dengan Logging

## Gambaran Umum
Tutorial ini mendemonstrasikan implementasi logging yang komprehensif dalam aplikasi Pyramid. Berdasarkan kelas view dari tutorial 15, tutorial ini menunjukkan cara mengumpulkan, mengorganisir, dan memanfaatkan informasi aplikasi melalui praktik logging terstruktur. Anda akan belajar mengimplementasikan logging di berbagai level, melacak siklus hidup request, memantau performa, dan menangani error secara efektif.

## Konsep Utama

### Dasar-Dasar Logging Aplikasi
Memahami level logging, format, dan praktik terbaik untuk aplikasi web.

### Pelacakan Siklus Hidup Request
Logging di seluruh siklus request-response.

### Pemantauan Performa
Mengukur dan mencatat waktu respons serta penggunaan sumber daya.

### Penanganan Error dan Debugging
Pengumpulan informasi error dan debugging yang komprehensif.

### Logging Terstruktur
Format log yang konsisten dengan informasi kontekstual.

## Detail Implementasi

### Konfigurasi Logging

```python
import logging

# Konfigurasi logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

Konfigurasi logging menyiapkan infrastruktur logging dasar dengan format dan level yang sesuai. Ini memastikan semua pesan log mengikuti struktur yang konsisten dengan timestamp, nama logger, dan level severity.

### Integrasi Logger Request

```python
def get_logger(request):
    """Menambahkan logger ke objek request."""
    return logging.getLogger('tutorial')

# Di fungsi main:
config.add_request_method(get_logger, 'logger', reify=True)
```

Menambahkan logger sebagai metode request membuatnya mudah diakses di seluruh aplikasi. Parameter `reify=True` memastikan logger dibuat sekali per request dan di-cache.

### Logging Level View

```python
@view_defaults(route_name='home', renderer='templates/home.html')
class HomeViews:
    def __init__(self, request):
        self.request = request
        self.logger = request.logger

    @view_config(request_method='GET')
    def home(self):
        self.logger.info(f"Halaman home diakses dari {self.request.remote_addr}")
        return {'title': 'Tutorial Logging', 'companies': list(COMPANIES.keys())}
```

Setiap kelas view menginisialisasi dengan logger dan mencatat event penting. Ini memberikan visibilitas ke pola penggunaan aplikasi dan membantu debugging.

### Logging Performa

```python
@view_config(request_method='GET')
def hello(self):
    start_time = time.time()
    self.logger.info(f"Halaman hello diminta untuk nama: {self.name}")

    result = {'name': self.name, 'greeting': f'Halo, {self.name}!'}

    end_time = time.time()
    self.logger.debug(f"Halaman hello dirender dalam {end_time - start_time:.4f} detik")

    return result
```

Logging performa mengukur waktu eksekusi dan mencatatnya di level yang sesuai. Debug level untuk timing detail, info level untuk operasi umum.

### Logging Error

```python
@view_config(request_method='POST', renderer='json')
def hello_post(self):
    try:
        data = self.request.json_body
        # Proses data
        return {'result': 'diproses'}
    except Exception as e:
        self.logger.error(f"Error memproses POST request: {str(e)}")
        return {'error': 'Data request tidak valid', 'details': str(e)}
```

Logging error menangkap exception dengan konteks, membantu mengidentifikasi dan menyelesaikan masalah. Baik error maupun respons yang ramah pengguna dicatat.

### Logging API

```python
@view_config(request_method='PUT', renderer='json')
def update_company(self):
    self.logger.info(f"PUT request untuk update company: {self.company_name}")

    try:
        update_data = self.request.json_body
        self.logger.debug(f"Data update diterima: {update_data}")
        # Proses update
        return {'message': 'Company berhasil diupdate'}
    except Exception as e:
        self.logger.error(f"Error mengupdate company {self.company_name}: {str(e)}")
        return {'error': str(e)}
```

Operasi API mencatat baik operasi yang berhasil maupun kegagalan, dengan logging level debug untuk data request detail.

## Level Logging dan Penggunaan

### DEBUG Level
Digunakan untuk informasi diagnostik detail:

```python
self.logger.debug(f"Waktu pemrosesan: {end_time - start_time:.4f} detik")
self.logger.debug(f"Data diterima: {data}")
```

### INFO Level
Digunakan untuk informasi umum aplikasi:

```python
self.logger.info(f"Halaman home diakses dari {self.request.remote_addr}")
self.logger.info(f"Berhasil memproses request untuk {self.name}")
```

### WARNING Level
Digunakan untuk situasi yang berpotensi bermasalah:

```python
self.logger.warning(f"Company tidak ditemukan: {self.company_name}")
```

### ERROR Level
Digunakan untuk masalah serius:

```python
self.logger.error(f"Error memproses request: {str(e)}")
```

## Logging Konteks Request

### Metadata Request

```python
def debug_info(self):
    debug_data = {
        'method': self.request.method,
        'url': str(self.request.url),
        'params': dict(self.request.params),
        'headers': dict(self.request.headers),
        'remote_addr': self.request.remote_addr,
        'timestamp': datetime.now().isoformat()
    }
    self.logger.debug(f"Debug data collected: {debug_data}")
    return debug_data
```

Logging konteks request menangkap informasi komprehensif tentang setiap request, berguna untuk debugging dan monitoring keamanan.

### Pelacakan Aktivitas Pengguna

```python
@view_config(route_name='logs', renderer='templates/logs.html')
class LogViews:
    def __call__(self):
        self.logger.info("Halaman logs diakses")
        # Demonstrasi level logging berbeda
        self.logger.debug("Ini adalah pesan debug")
        self.logger.info("Ini adalah pesan info")
        self.logger.warning("Ini adalah pesan warning")
        self.logger.error("Ini adalah pesan error")
```

Logging aktivitas pengguna melacak akses halaman dan mendemonstrasikan penggunaan level logging.

## Pola Logging Terstruktur

### Format Pesan yang Konsisten

```python
# Logging request
self.logger.info(f"{self.request.method} {self.request.path} dari {self.request.remote_addr}")

# Logging operasi
self.logger.info(f"Company {self.company_name} berhasil diupdate")

# Logging error
self.logger.error(f"Gagal memproses {operation}: {str(e)}")
```

### Informasi Kontekstual

```python
log_context = {
    'user_id': self.request.authenticated_userid,
    'session_id': self.request.session.get('id'),
    'request_id': getattr(self.request, 'id', 'unknown'),
    'timestamp': datetime.now().isoformat()
}
self.logger.info(f"Operasi selesai", extra=log_context)
```

## Pemantauan Performa

### Pelacakan Waktu Respons

```python
start_time = time.time()
# Proses request
result = self.process_request()
end_time = time.time()

response_time = end_time - start_time
self.logger.info(f"Request diproses dalam {response_time:.4f} detik")

if response_time > 1.0:  # Log request lambat
    self.logger.warning(f"Request lambat terdeteksi: {response_time:.4f} detik")
```

### Logging Penggunaan Sumber Daya

```python
import psutil
import os

def log_resource_usage(self):
    process = psutil.Process(os.getpid())
    memory_usage = process.memory_info().rss / 1024 / 1024  # MB
    cpu_percent = process.cpu_percent()

    self.logger.debug(f"Penggunaan memori: {memory_usage:.2f} MB, CPU: {cpu_percent:.1f}%")
```

## Pola Penanganan Error

### Try-Catch dengan Logging

```python
try:
    data = self.request.json_body
    result = self.process_data(data)
    return {'success': True, 'result': result}
except json.JSONDecodeError as e:
    self.logger.warning(f"JSON tidak valid diterima: {str(e)}")
    return {'error': 'Format JSON tidak valid'}
except Exception as e:
    self.logger.error(f"Error tak terduga: {str(e)}", exc_info=True)
    return {'error': 'Internal server error'}
```

### Logging Error Validasi

```python
def validate_company_data(self, data):
    errors = []
    if 'name' not in data:
        errors.append('name diperlukan')
        self.logger.warning("Pembuatan company gagal: field name hilang")

    if errors:
        self.logger.error(f"Validasi gagal untuk data company: {errors}")
        raise ValidationError(errors)
```

## Logging Keamanan

### Event Autentikasi

```python
def log_authentication(self, username, success):
    if success:
        self.logger.info(f"Login berhasil untuk user: {username}")
    else:
        self.logger.warning(f"Percobaan login gagal untuk user: {username} dari {self.request.remote_addr}")
```

### Kontrol Akses

```python
def check_permission(self, resource, action):
    if not self.has_permission(resource, action):
        self.logger.warning(f"Akses ditolak: {action} pada {resource} untuk user {self.request.authenticated_userid}")
        raise HTTPForbidden()
```

## Analisis dan Pemantauan Log

### Agregasi Log

```python
# Contoh pola agregasi log
error_count = 0
request_count = 0

# Di middleware atau tugas periodik
def analyze_logs():
    # Hitung error dalam jam terakhir
    # Hitung request berdasarkan endpoint
    # Identifikasi request lambat
    # Deteksi pola tidak biasa
```

### Alerting

```python
def check_error_threshold():
    recent_errors = get_recent_errors()
    if len(recent_errors) > ERROR_THRESHOLD:
        # Kirim alert
        self.logger.critical(f"Batas error terlampaui: {len(recent_errors)} error dalam jam terakhir")
```

## Testing Logging

### Unit Testing Output Log

```python
def test_logging():
    with mock.patch('logging.Logger.info') as mock_info:
        view = HomeViews(dummy_request)
        view.home()
        mock_info.assert_called_with("Halaman home diakses dari 127.0.0.1")
```

### Integration Testing

```python
def test_request_logging(app):
    with mock.patch('logging.Logger.info') as mock_info:
        app.get('/')
        assert mock_info.called
        call_args = mock_info.call_args[0][0]
        assert 'Halaman home diakses' in call_args
```

## Manajemen Konfigurasi

### Logging Berbasis Environment

```python
import os

log_level = getattr(logging, os.environ.get('LOG_LEVEL', 'INFO').upper())
logging.basicConfig(level=log_level)
```

### Konfigurasi Terstruktur

```ini
[logger_tutorial]
level = DEBUG
handlers = console,file
qualname = tutorial

[handler_file]
class = FileHandler
args = ('app.log',)
formatter = detailed
```

## Praktik Terbaik

### Panduan Pesan Log

- Gunakan format yang konsisten
- Sertakan konteks yang relevan
- Hindari informasi sensitif
- Gunakan level logging yang sesuai

### Pertimbangan Performa

- Log secara asynchronous jika memungkinkan
- Gunakan logging terstruktur untuk parsing yang lebih baik
- Implementasikan rotasi log
- Pantau ukuran file log

### Pertimbangan Keamanan

- Jangan pernah mencatat password atau data sensitif
- Sanitasi input pengguna di log
- Implementasikan kontrol akses log
- Tinjau dan analisis log secara berkala

## Analisis

### Manfaat Logging Komprehensif

- **Debugging**: Identifikasi dan resolusi masalah yang lebih mudah
- **Monitoring**: Visibilitas real-time ke kesehatan aplikasi
- **Keamanan**: Pelacakan aktivitas mencurigakan
- **Performa**: Identifikasi bottleneck dan peluang optimasi
- **Auditing**: Kebutuhan compliance dan regulasi

### Overhead Logging

- **Dampak Performa**: Operasi logging mengonsumsi sumber daya
- **Kebutuhan Penyimpanan**: File log dapat tumbuh dengan cepat
- **Masalah Privasi**: Penanganan data pribadi yang hati-hati

### Pola Implementasi

- **Konfigurasi Terpusat**: Setup logging yang konsisten di seluruh aplikasi
- **Propagasi Konteks**: ID request dan konteks pengguna di seluruh call stack
- **Data Terstruktur**: Log berformat JSON untuk analisis yang lebih baik
- **Level Logging**: Penggunaan DEBUG, INFO, WARNING, ERROR yang tepat

### Faktor Skalabilitas

- **Agregasi Log**: Logging terpusat untuk sistem terdistribusi
- **Logging Asynchronous**: Operasi log non-blocking
- **Rotasi Log**: Manajemen otomatis ukuran file log
- **Kompresi**: Optimasi penyimpanan untuk log historis

## Kesimpulan

Logging yang komprehensif sangat penting untuk aplikasi web modern. Tutorial ini mendemonstrasikan cara mengimplementasikan logging di seluruh aplikasi Pyramid, dari pelacakan request dasar hingga pemantauan performa lanjutan dan penanganan error. Praktik logging yang efektif memungkinkan debugging, monitoring, keamanan, dan pemeliharaan aplikasi web yang lebih baik. Memahami pola-pola ini memungkinkan developer membangun sistem yang lebih robust, observable, dan maintainable.