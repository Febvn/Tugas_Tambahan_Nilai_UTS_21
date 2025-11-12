# Tutorial 19: Database Menggunakan SQLAlchemy

## Gambaran Umum
Tutorial ini mendemonstrasikan cara mengintegrasikan SQLAlchemy, sebuah library Object-Relational Mapping (ORM) yang powerful, dengan aplikasi Pyramid. Ini mencakup setup database, definisi model, manajemen session, dan operasi CRUD, memberikan fondasi untuk membangun aplikasi web berbasis data.

## Konsep Utama

### SQLAlchemy ORM
Memahami Object-Relational Mapping dan bagaimana hal itu menyederhanakan interaksi database.

### Model Database
Mendefinisikan kelas Python yang memetakan ke tabel database.

### Manajemen Session
Mengelola koneksi database dan transaksi.

### Operasi CRUD
Mengimplementasikan operasi Create, Read, Update, dan Delete.

### Inisialisasi Database
Menyiapkan dan mengisi skema database.

## Detail Implementasi

### Definisi Model SQLAlchemy

```python
from sqlalchemy import (
    Column,
    Integer,
    Text,
    DateTime,
    ForeignKey,
)
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import (
    scoped_session,
    sessionmaker,
    relationship,
)

Base = declarative_base()

class Page(Base):
    __tablename__ = 'pages'
    id = Column(Integer, primary_key=True)
    name = Column(Text, unique=True)
    data = Column(Text)
    creator_id = Column(Integer, ForeignKey('users.id'))
    creator = relationship('User', backref='pages')

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(Text, unique=True)
    email = Column(Text, unique=True)
```

Model mendefinisikan skema database menggunakan sintaks deklaratif SQLAlchemy. Hubungan antar tabel dibuat menggunakan `relationship()` dan `ForeignKey`.

### Konfigurasi Session Database

```python
from zope.sqlalchemy import ZopeTransactionExtension

DBSession = scoped_session(sessionmaker(extension=ZopeTransactionExtension()))
```

`ZopeTransactionExtension` mengintegrasikan session SQLAlchemy dengan manajemen transaksi Pyramid, memastikan perilaku commit/rollback yang tepat.

### Skrip Inisialisasi Database

```python
def main(argv=sys.argv):
    config_uri = argv[1]
    setup_logging(config_uri)
    settings = get_appsettings(config_uri, options=options)
    engine = engine_from_config(settings, 'sqlalchemy.')
    DBSession.configure(bind=engine)

    Base.metadata.create_all(engine)
```

Skrip inisialisasi membuat semua tabel yang didefinisikan dalam model dan mengisinya dengan data awal.

### Fungsi View dengan Operasi Database

```python
@view_config(route_name='page', renderer='templates/page.html')
def page_view(request):
    pagename = request.matchdict['pagename']
    page = DBSession.query(Page).filter_by(name=pagename).first()
    if page is None:
        raise HTTPNotFound('Halaman tidak ditemukan')

    return dict(page=page, user=get_user(request))

@view_config(route_name='add_page', renderer='templates/edit.html', permission='edit')
def add_page_view(request):
    pagename = request.matchdict['pagename']
    if 'form.submitted' in request.params:
        body = request.params['body']
        page = Page(name=pagename, data=body)
        page.creator_id = get_user(request).id
        DBSession.add(page)
        return HTTPFound(location=request.route_url('page', pagename=pagename))
```

View melakukan query dan modifikasi database menggunakan session yang dikonfigurasi.

## Analisis

### Manfaat Integrasi SQLAlchemy

- **Abstraksi**: Operasi database dilakukan menggunakan objek Python
- **Portabilitas**: Kode bekerja dengan berbagai backend database
- **Produktivitas**: Mengurangi kode SQL boilerplate
- **Maintainability**: Perubahan pada skema database tercermin dalam kode
- **Performa**: Generasi dan eksekusi query yang efisien

### Manajemen Session Database

- **Scoped Sessions**: Session thread-local mencegah masalah konkurensi
- **Integrasi Transaksi**: Commit/rollback otomatis dengan transaksi Pyramid
- **Connection Pooling**: Penggunaan ulang koneksi database yang efisien
- **Lazy Loading**: Objek terkait dimuat on-demand

### Pertimbangan Keamanan

- **Validasi Input**: Semua input pengguna harus divalidasi sebelum operasi database
- **Pencegahan SQL Injection**: SQLAlchemy secara otomatis meng-escape parameter
- **Pengecekan Izin**: Operasi database harus menghormati aturan otorisasi
- **Sanitisasi Data**: Data pengguna harus disanitasi sebelum penyimpanan

### Optimasi Performa

- **Optimasi Query**: Gunakan `selectinload` atau `joinedload` untuk relasi
- **Indexing**: Tambahkan indeks database untuk kolom yang sering di-query
- **Caching**: Implementasikan lapisan caching untuk data yang sering diakses
- **Pagination**: Batasi set hasil untuk dataset besar

### Praktik Terbaik

- **Pemisahan Model**: Jaga logika bisnis terpisah dari model
- **Skrip Migrasi**: Gunakan Alembic untuk perubahan skema database
- **Testing**: Gunakan database in-memory untuk unit test
- **Konfigurasi Koneksi**: Simpan URL database di file konfigurasi
- **Penanganan Error**: Implementasikan penanganan exception yang tepat untuk error database

## Kesimpulan

SQLAlchemy menyediakan cara yang powerful dan fleksibel untuk bekerja dengan database dalam aplikasi Pyramid. Dengan mengabstraksi operasi database ke dalam objek Python, hal itu menyederhanakan pengembangan dan meningkatkan maintainability. Memahami pola dan praktik terbaik SQLAlchemy memungkinkan pembuatan aplikasi berbasis data yang robust dan scalable. Manajemen session dan penanganan transaksi yang tepat memastikan integritas data dan keandalan aplikasi.