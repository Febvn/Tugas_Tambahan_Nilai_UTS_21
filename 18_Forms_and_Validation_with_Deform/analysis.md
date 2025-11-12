# Tutorial 18: Form dan Validasi dengan Deform

## Gambaran Umum

Tutorial ini mendemonstrasikan cara membuat form web yang robust menggunakan Deform, sebuah library generasi form HTML Python yang dibangun di atas Colander (library validasi data dan deserialisasi). Deform menyediakan solusi komprehensif untuk generasi form, validasi, dan rendering dalam aplikasi Pyramid.

## Konsep Utama

### Apa itu Deform?

Deform adalah library Python untuk menghasilkan form HTML dari skema yang didefinisikan menggunakan Colander. Ini menyediakan:

- **Generasi form berbasis skema**: Form didefinisikan menggunakan skema Python
- **Validasi otomatis**: Validasi sisi client dan server
- **Sistem widget**: Kumpulan widget form yang kaya (input teks, checkbox, select, dll.)
- **Integrasi Bootstrap**: Dukungan framework CSS Bootstrap bawaan
- **Arsitektur yang dapat diperluas**: Widget dan validator kustom

### Sistem Skema Colander

Colander menyediakan validasi data dan deserialisasi:

- **Node skema**: Mendefinisikan tipe data dan aturan validasi
- **Validator**: Fungsi validasi bawaan dan kustom
- **Serialisasi/Deserialisasi**: Konversi antara objek Python dan representasi eksternal
- **Penanganan error**: Pelaporan error yang komprehensif

## Detail Implementasi

### Konfigurasi Aplikasi

Aplikasi menyertakan resource statis Deform dan mengkonfigurasi templating Jinja2:

```python
config.add_static_view('deform_static', 'deform:static/')
config.include('pyramid_jinja2')
config.add_jinja2_renderer('.html')
```

### Definisi Skema

#### Skema Form Kontak
```python
class Contact(colander.MappingSchema):
    name = colander.SchemaNode(
        colander.String(),
        title="Nama",
        description="Nama lengkap Anda",
        validator=colander.Length(min=2, max=100)
    )
    email = colander.SchemaNode(
        colander.String(),
        title="Email",
        description="Alamat email Anda",
        validator=colander.Email()
    )
    message = colander.SchemaNode(
        colander.String(),
        title="Pesan",
        description="Pesan Anda",
        widget=deform.widget.TextAreaWidget(rows=10),
        validator=colander.Length(min=10, max=1000)
    )
```

#### Skema Registrasi Pengguna
```python
class User(colander.MappingSchema):
    name = colander.SchemaNode(
        colander.String(),
        title="Nama Lengkap",
        validator=colander.Length(min=3, max=100)
    )
    age = colander.SchemaNode(
        colander.Integer(),
        title="Usia",
        validator=colander.Range(min=13, max=120)
    )
    email = colander.SchemaNode(
        colander.String(),
        validator=colander.Email()
    )
    password = colander.SchemaNode(
        colander.String(),
        validator=colander.Length(min=8),
        widget=deform.widget.PasswordWidget()
    )
    confirm_password = colander.SchemaNode(
        colander.String(),
        widget=deform.widget.PasswordWidget()
    )

    def validator(self, node, cstruct):
        if cstruct.get('password') != cstruct.get('confirm_password'):
            raise colander.Invalid(node, "Password tidak cocok")
```

#### Skema Form Sequence
```python
class SequenceItem(colander.MappingSchema):
    name = colander.SchemaNode(colander.String(), title="Nama")
    value = colander.SchemaNode(colander.Integer(), title="Nilai")

class SequenceForm(colander.MappingSchema):
    title = colander.SchemaNode(colander.String(), title="Judul Form")
    items = colander.SchemaNode(
        colander.Sequence(),
        SequenceItem(),
        title="Item",
        widget=deform.widget.SequenceWidget(min_len=1, max_len=10)
    )
```

### Pemrosesan Form

#### Penanganan Form Dasar
```python
@view_config(route_name='contact', renderer='templates/contact.html')
def contact(request):
    schema = Contact()
    form = deform.Form(schema, buttons=('submit',))

    if 'submit' in request.POST:
        controls = request.POST.items()
        try:
            appstruct = form.validate(controls)
            # Proses data form yang valid
            request.session.flash("Terima kasih atas pesan Anda!", 'success')
            return HTTPFound(location=request.route_url('home'))
        except deform.ValidationFailure as e:
            return {'form': e.render()}

    return {'form': form.render()}
```

### Tipe Widget

#### Widget Input Teks
- `TextInputWidget`: Input teks dasar
- `TextAreaWidget`: Input teks multi-baris
- `PasswordWidget`: Input password (tersembunyi)
- `HiddenWidget`: Field form tersembunyi

#### Widget Seleksi
- `SelectWidget`: Seleksi dropdown
- `RadioChoiceWidget`: Seleksi radio button
- `CheckboxChoiceWidget`: Seleksi multiple checkbox
- `CheckboxWidget`: Single checkbox

#### Widget Sequence
- `SequenceWidget`: Daftar dinamis dengan fungsi tambah/hapus

#### Widget Tanggal/Waktu
- `DateInputWidget`: Pemetik tanggal
- `DateTimeInputWidget`: Pemetik tanggal dan waktu

### Tipe Validasi

#### Validator Bawaan
- `Length(min, max)`: Validasi panjang string
- `Range(min, max)`: Validasi rentang numerik
- `Email()`: Validasi format email
- `Regex(pattern)`: Validasi ekspresi reguler
- `OneOf(choices)`: Nilai harus ada dalam daftar
- `NoneOf(choices)`: Nilai tidak boleh ada dalam daftar

#### Validator Kustom
```python
def custom_validator(node, value):
    if not value.startswith('prefix_'):
        raise colander.Invalid(node, "Nilai harus diawali dengan 'prefix_'")

class CustomSchema(colander.MappingSchema):
    field = colander.SchemaNode(
        colander.String(),
        validator=custom_validator
    )
```

### Penanganan Error

#### Kegagalan Validasi
```python
try:
    appstruct = form.validate(controls)
except deform.ValidationFailure as e:
    # Validasi form gagal
    return {'form': e.render()}
```

#### Pesan Error Kustom
```python
name = colander.SchemaNode(
    colander.String(),
    validator=colander.Length(min=2, max=100),
    title="Nama",
    description="Masukkan nama lengkap Anda",
    missing_msg="Nama diperlukan",
    too_short="Nama harus minimal ${min} karakter",
    too_long="Nama harus maksimal ${max} karakter"
)
```

## Fitur yang Diimplementasikan

### 1. Form Kontak
- Form dasar dengan field nama, email, dan pesan
- Validasi sisi server
- Pesan sukses/error dengan flash messages
- Render form dengan gaya Bootstrap

### 2. Form Registrasi Pengguna
- Form registrasi komprehensif
- Validasi konfirmasi password
- Beberapa tipe input (teks, email, password, select, checkbox)
- Validasi usia dengan pengecekan rentang
- Seleksi minat dengan checkbox
- Dropdown negara
- Field biografi opsional

### 3. Form Sequence
- Form dinamis dengan fungsi tambah/hapus
- Beberapa item dengan pasangan nama-nilai
- Batas minimum dan maksimum item
- Validasi item individual

### 4. Validasi Form
- Umpan balik validasi sisi client
- Validasi sisi server dengan pesan error detail
- Aturan validasi kustom (konfirmasi password)
- Umpan balik validasi real-time

### 5. Antarmuka Pengguna
- Desain responsif berbasis Bootstrap
- Penyorotan field form dan state fokus
- Styling state error dan sukses
- Indikator kekuatan password
- State loading selama pengiriman form

## Implementasi Teknis

### Fungsi View

#### View Form Kontak
```python
@view_config(route_name='contact', renderer='templates/contact.html')
def contact(request):
    schema = Contact()
    form = deform.Form(schema, buttons=('submit',))

    if 'submit' in request.POST:
        controls = request.POST.items()
        try:
            appstruct = form.validate(controls)
            request.session.flash(
                f"Terima kasih {appstruct['name']}! Pesan Anda telah dikirim.",
                'success'
            )
            return HTTPFound(location=request.route_url('home'))
        except deform.ValidationFailure as e:
            return {'form': e.render(), 'title': 'Form Kontak'}

    return {'form': form.render(), 'title': 'Form Kontak'}
```

#### View Form Pengguna
```python
@view_config(route_name='user_form', renderer='templates/user_form.html')
def user_form(request):
    schema = User()
    form = deform.Form(schema, buttons=('submit',))

    if 'submit' in request.POST:
        controls = request.POST.items()
        try:
            appstruct = form.validate(controls)
            request.session.flash(
                f"Selamat datang {appstruct['name']}! Akun Anda telah dibuat.",
                'success'
            )
            return HTTPFound(location=request.route_url('home'))
        except deform.ValidationFailure as e:
            return {'form': e.render(), 'title': 'Registrasi Pengguna'}

    return {'form': form.render(), 'title': 'Registrasi Pengguna'}
```

#### View Form Sequence
```python
@view_config(route_name='sequence_form', renderer='templates/sequence_form.html')
def sequence_form(request):
    schema = SequenceForm()
    form = deform.Form(schema, buttons=('submit',))

    if 'submit' in request.POST:
        controls = request.POST.items()
        try:
            appstruct = form.validate(controls)
            item_count = len(appstruct['items'])
            request.session.flash(
                f"Form '{appstruct['title']}' dikirim dengan {item_count} item!",
                'success'
            )
            return HTTPFound(location=request.route_url('home'))
        except deform.ValidationFailure as e:
            return {'form': e.render(), 'title': 'Form Sequence'}

    return {'form': form.render(), 'title': 'Form Sequence'}
```

### Integrasi Template

#### Render Form
```html
<div class="form-container">
    {{ form|safe }}
</div>
```

#### Flash Messages
```html
{% for message in request.session.pop_flash() %}
<div class="alert alert-{{ 'success' if 'success' in message.category else 'danger' }}">
    {{ message }}
</div>
{% endfor %}
```

### Peningkatan JavaScript

#### Validasi Form
```javascript
function validateEmail(input) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    const isValid = emailRegex.test(input.value);

    if (input.value && !isValid) {
        showFieldError(input, 'Harap masukkan alamat email yang valid');
    }
}

function validatePasswordStrength(input) {
    // Perhitungan kekuatan password dan umpan balik visual
}
```

## Pertimbangan Keamanan

### Keamanan Form
- Perlindungan CSRF melalui dukungan CSRF bawaan Pyramid
- Sanitisasi input melalui validasi Colander
- Penyembunyian field password
- Penanganan session yang aman untuk flash messages

### Keamanan Validasi
- Validasi sisi server sebagai pertahanan utama
- Validasi sisi client untuk pengalaman pengguna
- Batas panjang input untuk mencegah buffer overflow
- Validasi email untuk mencegah data yang rusak

## Praktik Terbaik

### Desain Skema
- Gunakan judul dan deskripsi field yang deskriptif
- Berikan pesan error yang membantu
- Atur batasan validasi yang sesuai
- Gunakan tipe widget yang sesuai untuk tipe data

### Penanganan Form
- Selalu validasi di sisi server
- Tangani kegagalan validasi dengan baik
- Berikan umpan balik sukses/error yang jelas
- Gunakan redirect HTTP yang sesuai setelah pengiriman berhasil

### Pengalaman Pengguna
- Berikan umpan balik validasi real-time
- Gunakan tipe input yang sesuai (email, number, dll.)
- Kelompokkan field terkait secara logis
- Berikan teks placeholder dan deskripsi yang membantu

## Fitur Lanjutan

### Widget Kustom
```python
class CustomWidget(deform.widget.Widget):
    def serialize(self, field, cstruct, **kw):
        # Logika serialisasi kustom
        pass

    def deserialize(self, field, pstruct):
        # Logika deserialisasi kustom
        pass
```

### Validator Kustom
```python
def unique_username_validator(node, value):
    # Periksa database untuk username unik
    if not is_username_unique(value):
        raise colander.Invalid(node, "Username sudah ada")

class RegistrationSchema(colander.MappingSchema):
    username = colander.SchemaNode(
        colander.String(),
        validator=unique_username_validator
    )
```

### Pre-populasi Form
```python
# Pre-populasi form dengan data yang ada
form = deform.Form(schema, buttons=('submit',))
appstruct = {'name': 'John Doe', 'email': 'john@example.com'}
form_rendered = form.render(appstruct)
```

### Penanganan Upload File
```python
import colander
import deform.widget

class FileUpload(colander.MappingSchema):
    file = colander.SchemaNode(
        deform.FileData(),
        widget=deform.widget.FileUploadWidget()
    )
```

## Menguji Aplikasi

1. **Mulai aplikasi**:
   ```bash
   cd 18_Forms_and_Validation_with_Deform
   pserve development.ini
   ```

2. **Uji form kontak**:
   - Kunjungi http://localhost:6543/contact
   - Coba kirim dengan field yang hilang
   - Coba format email tidak valid
   - Kirim form yang valid

3. **Uji registrasi pengguna**:
   - Kunjungi http://localhost:6543/user
   - Tes konfirmasi password
   - Coba skenario validasi berbeda
   - Kirim form lengkap

4. **Uji form sequence**:
   - Kunjungi http://localhost:6543/sequence
   - Tambah dan hapus item
   - Tes validasi pada item individual
   - Kirim form dengan beberapa item

5. **Uji umpan balik validasi**:
   - Amati validasi real-time
   - Periksa styling pesan error
   - Verifikasi state sukses

## Pertimbangan Performa

- Form Deform dirender di sisi server
- Aset statis (CSS/JS) harus di-cache
- Form besar dapat diuntungkan dari pagination
- Widget sequence dapat mempengaruhi performa dengan banyak item

## Kesimpulan

Tutorial ini mendemonstrasikan penanganan form komprehensif dengan Deform dan Colander dalam aplikasi Pyramid. Implementasi ini menampilkan:

- Definisi form berbasis skema
- Validasi komprehensif
- Ekosistem widget yang kaya
- UI profesional dengan Bootstrap
- Peningkatan sisi client
- Praktik keamanan terbaik
- Optimasi pengalaman pengguna

Deform menyediakan sistem yang powerful dan fleksibel untuk membangun form web kompleks dengan validasi yang robust, menjadikannya pilihan yang sangat baik untuk aplikasi Pyramid yang membutuhkan penanganan form yang canggih.