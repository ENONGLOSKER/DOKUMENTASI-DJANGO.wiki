# DJANGO ORM
Dalam Django ORM, ada berbagai operasi yang dapat Anda lakukan untuk berinteraksi dengan database

-Create (Membuat)
```
## Membuat dan menyimpan objek baru
author = Author(name="J.K. Rowling")
author.save()

## Atau dengan metode create
book = Book.objects.create(title="Harry Potter and the Sorcerer's Stone", author=author)
```
-Read (Membaca)
```
# Mendapatkan semua objek
all_books = Book.objects.all()

# Mendapatkan satu objek
book = Book.objects.get(pk=1)

# Filter objek
books_by_rowling = Book.objects.filter(author__name="J.K. Rowling")

# Mendapatkan objek pertama
first_book = Book.objects.first()

# Mendapatkan objek terakhir
last_book = Book.objects.last()

# Mendapatkan objek berdasarkan kondisi
books_containing_harry = Book.objects.filter(title__icontains="Harry")
```

-Update (Memperbarui)
```
# Mendapatkan objek dan memperbaruinya
book = Book.objects.get(pk=1)
book.title = "Harry Potter and the Philosopher's Stone"
book.save()

# Atau dengan metode update
Book.objects.filter(pk=1).update(title="Harry Potter and the Philosopher's Stone")
```

-Delete (Menghapus)
```
# Mendapatkan objek dan menghapusnya
book = Book.objects.get(pk=1)
book.delete()

# Atau dengan metode delete
Book.objects.filter(pk=1).delete()
```