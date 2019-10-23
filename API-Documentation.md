# API DOCUMENTATION

### 1. USERS
***
**HTTP METHOD**: GET

**URI**: /signin

**SERVICE**: -

**SERVICE METHOD**: -

**REQUEST BODY**: {
	"email":"agus@gmail.com",
	"password":"agu95699"
        }

**RESPONSE BODY**: {
    "tokenType": "Bearer",
    "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhZ3VzQGdtYWlsLmNvbSIsImlhdCI6MTU2NTQ5ODYzMCwiZXhwIjoxNTY1NDk4NzE3fQ.lv22FjVYofPgPIDwavzol9kZACdtgNNPB3KHeL7lzf5uUa9fzTjD8_-qBrveKBznQx3TYbvBJqWF0SY7p2qz3w"
}

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: login kedalam aplikasi menggunakan email dan password 

***
**HTTP METHOD**: GET

**URI**: /userloggedin

**SERVICE**: -

**SERVICE METHOD**: -

**REQUEST BODY**: screenshot

**RESPONSE BODY**: {
    "id": "c9d679a8-7e11-403a-abe4-bcdaee0ff820",
    "name": "Agus",
    "username": "agus@gmail.com",
    "idCompany": {
        "id": "9e39aa8b-ca0f-467c-b828-239a7eb090e0",
        "idCompany": {
            "id": "b50fc31e-92fb-4cd9-ac2d-059def26d222",
            "kode": "COM003",
            "nama": "PT D",
            "jatahCuti": 20,
            "toleransiKeterlambatan": 15,
            "idStatus": {
                "id": "9916d4e4-2cbf-4569-a631-bfbd7d16b3e7",
                "status": "Inactive"
            },
            "createdAt": "2019-08-11 10:00:24",
            "updatedAt": null,
            "createdBy": null,
            "updatedBy": null
        },
        "idUnit": null,
        "idPosisi": null
    },
    "authorities": [
        {
            "authority": "Super Admin"
        }
    ],
    "enabled": true,
    "credentialsNonExpired": true,
    "accountNonLocked": true,
    "accountNonExpired": true
}

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil data user yang sedang Loggin 
***

**HTTP METHOD**: GET

**URI**: /user

**SERVICE**: UserService

**SERVICE METHOD**: findByFilter()

**REQUEST BODY**: {
    "kode": null,
    "nama": null,
    "alamat": null,
    "tglLahir": null,
    "email": null,
    "telp": null,
    "foto": null,
    "idStatus": {
        "id": null
    }
}

**RESPONSE BODY**: [
    {
        "id": "c9d679a8-7e11-403a-abe4-bcdaee0ff820",
        "kode": "USER003",
        "nama": "Agus",
        "alamat": "Magelang",
        "tglLahir": "1990-08-10",
        "telp": "000",
        "email": "agus@gmail.com",
        "password": "$2a$10$d.vq3NOevCghUHXSKflO4uf.MhS7J7/Nzkj8VPRlWa8WMALI/kjPK",
        "foto": "foto",
        "createdAt": "2019-08-11 03:00:24",
        "updatedAt": null,
        "createdBy": null,
        "updatedBy": null,
        "idStatus": {
            "id": "1ead5a90-5005-4566-bad3-2ab977acec8f",
            "status": "Active"
        }
    },
    {
        "id": "1ce91931-0596-434d-a261-a5f6a5b11eee",
        "kode": "user007",
        "nama": "Sule",
        "alamat": "tgr",
        "tglLahir": "1995-08-07",
        "telp": "87612414341",
        "email": "sule@gmailcom",
        "password": "$2a$10$waKIv59nqPQ1xYBi9wO56O/e1H0vh3BZxUx6LJR1H9B7w9CZaZ1Jq",
        "foto": "null",
        "createdAt": "2019-08-11 04:09:44",
        "updatedAt": null,
        "createdBy": {
            "id": "c9d679a8-7e11-403a-abe4-bcdaee0ff820",
            "kode": "USER003",
            "nama": "Agus",
            "alamat": "Magelang",
            "tglLahir": "1990-08-10",
            "telp": "000",
            "email": "agus@gmail.com",
            "password": "$2a$10$d.vq3NOevCghUHXSKflO4uf.MhS7J7/Nzkj8VPRlWa8WMALI/kjPK",
            "foto": "foto",
            "createdAt": "2019-08-11 03:00:24",
            "updatedAt": null,
            "createdBy": null,
            "updatedBy": null,
            "idStatus": {
                "id": "1ead5a90-5005-4566-bad3-2ab977acec8f",
                "status": "Active"
            }
        },
        "updatedBy": null,
        "idStatus": {
            "id": "1ead5a90-5005-4566-bad3-2ab977acec8f",
            "status": "Active"
        }
    }
]

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data user atau berdasarkan filter dari request body
***
**HTTP METHOD**: POST

**URI**: /user

**SERVICE**: UserService

**SERVICE METHOD**: saveWithTipeUser()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambah user baru beserta tipe user oleh super admin
***
**HTTP METHOD**: PUT

**URI**: /user

**SERVICE**: UserService

**SERVICE METHOD**: update()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengubah data user oleh semua role
***
**HTTP METHOD**: DELETE

**URI**: /user

**SERVICE**: UserService

**SERVICE METHOD**: delete()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengubah status menjadi inactive user oleh super admin
***
**HTTP METHOD**: POST

**URI**: /users

**SERVICE**: UserService

**SERVICE METHOD**: saveWithCompanyUnitPosisi()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambah data user beserta unit, posisi, company, tipe user oleh super admin
***
### 2. company
**HTTP METHOD**: POST

**URI**: /company

**SERVICE**: CompanyService

**SERVICE METHOD**: save()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mendaftarkan company baru.
***
**HTTP METHOD**: PUT

**URI**: /company

**SERVICE**: CompanyService

**SERVICE METHOD**: update()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengupdate company.
***
**HTTP METHOD**: GET

**URI**: /companies

**SERVICE**: CompanyService

**SERVICE METHOD**: findAll()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mendapatkan semua data company.
***
**HTTP METHOD**: GET

**URI**: /company

**SERVICE**: CompanyService

**SERVICE METHOD**: findByFilter()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mendapatkan beberapa data company.
***
### 3. unit
**HTTP METHOD**: POST

**URI**: /unit

**SERVICE**: UnitService

**SERVICE METHOD**: save()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambah unit baru oleh super admin
***
**HTTP METHOD**: GET

**URI**: /unit

**SERVICE**: UnitService

**SERVICE METHOD**: findByFilter()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menampilkan seluruh unit atau berdasarkan filter
***
**HTTP METHOD**: DELETE

**URI**: /unit

**SERVICE**: UnitService

**SERVICE METHOD**: delete()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengubah status unit menjadi inactive oleh super admin
***
### 4. posisi
**HTTP METHOD**: GET

**URI**: /posisi

**SERVICE**: PosisiService

**SERVICE METHOD**: findByFilter()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menampilkan seluruh posisi atau berdasarkan filter
***
**HTTP METHOD**: POST

**URI**: /posisi

**SERVICE**: PosisiService

**SERVICE METHOD**: save()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambah posisi baru oleh super admin
***
**HTTP METHOD**: DELETE

**URI**: /posisi

**SERVICE**: PosisiService

**SERVICE METHOD**: delete()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengubah status posisi menjadi inactive oleh super admin
***
### 5. company_unit_posisi
**HTTP METHOD**: GET

**URI**: /companyunitposisi

**SERVICE**: CompanyUnitPosisiService

**SERVICE METHOD**: findByFilter()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menampilkan seluruh company unit posisi atau berdasarkan filter
***
**HTTP METHOD**: POST

**URI**: /companyunitposisi

**SERVICE**: CompanyUnitPosisiService

**SERVICE METHOD**: save()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambah company unit posisi baru oleh super admin
***
### 6. user_company
**HTTP METHOD**: GET

**URI**: /usercompany

**SERVICE**: UserCompanyService

**SERVICE METHOD**: findByFilter()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menampilkan seluruh user company atau berdasarkan filter
***
**HTTP METHOD**: POST

**URI**: /usercompany

**SERVICE**: UserCompanyService

**SERVICE METHOD**: save()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambah user company baru oleh super admin
***
### 7. shift
***
**HTTP METHOD**: GET

**URI**: /shift

**SERVICE**: ShiftService

**SERVICE METHOD**: getAllShift()

**REQUEST BODY**: -

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data Shift
***
**HTTP METHOD**: POST

**URI**: /shift

**SERVICE**: ShiftService

**SERVICE METHOD**: insertShift()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**:
***
**HTTP METHOD**: PUT

**URI**: /shift

**SERVICE**: ShiftService

**SERVICE METHOD**: updateShift()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**:
***
### 8. project
***
**HTTP METHOD**: GET

**URI**: /project

**SERVICE**: ProjectService

**SERVICE METHOD**: getAllProject()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data project
***
**HTTP METHOD**: POST

**URI**: /project

**SERVICE**: ProjectService

**SERVICE METHOD**: insertProject()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**:
***
**HTTP METHOD**: PUT

**URI**: /project

**SERVICE**: ProjectService

**SERVICE METHOD**: updateProject()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**:
***
### 9. shift_project
***
**HTTP METHOD**: GET

**URI**: /shift-project

**SERVICE**: ShiftProjectService

**SERVICE METHOD**: findAll()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data ShiftProject
***
**HTTP METHOD**: GET/POST/PUT/PATCH/DELETE

**URI**: /shift-project

**SERVICE**: ShiftProjectService

**SERVICE METHOD**:

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**:
***
### 10. user_shift_project
***
**HTTP METHOD**: GET

**URI**: /user-shift-project

**SERVICE**: UserShiftProjectService

**SERVICE METHOD**: findAll()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data user yang tergabung dalam project
***
**HTTP METHOD**: GET/POST/PUT/PATCH/DELETE

**URI**: /user-shift-project

**SERVICE**: UserShiftProjectService

**SERVICE METHOD**:

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**:
***
### 11. libur
***
**HTTP METHOD**: GET

**URI**: /libur

**SERVICE**: LiburService

**SERVICE METHOD**: findAll()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data hari libur
***
**HTTP METHOD**: GET

**URI**: /libur

**SERVICE**: LiburService

**SERVICE METHOD**: findByFilter(Libur libur)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data hari libur menggunakan filter tertentu
***
**HTTP METHOD**: POST

**URI**: /libur

**SERVICE**: LiburService

**SERVICE METHOD**: insertLibur(Libur libur)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambahkan satu/beberapa data master hari libur
***
**HTTP METHOD**: PUT

**URI**: /libur

**SERVICE**: LiburService

**SERVICE METHOD**: updateLibur(Libur libur)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengedit satu/beberapa data master hari libur
***
### 12. libur_company
***
**HTTP METHOD**: GET

**URI**: /libur-company

**SERVICE**: LiburCompanyService

**SERVICE METHOD**: findAll()

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data hari libur relation dengan company
***
**HTTP METHOD**: GET

**URI**: /libur-company

**SERVICE**: LiburCompanyService

**SERVICE METHOD**: findByFilter(LiburCompany liburCompany)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengambil seluruh data hari libur relation dengan company menggunakan filter tertentu
***
**HTTP METHOD**: POST

**URI**: /libur-company

**SERVICE**: LiburCompanyService

**SERVICE METHOD**: insertLiburCompany(LiburCompany liburCompany)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Menambahkan satu/beberapa data hari libur relation dengan company
***
**HTTP METHOD**: PUT

**URI**: /libur-company

**SERVICE**: LiburCompanyService

**SERVICE METHOD**: updateLiburCompany(LiburCompany liburCompany)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Mengedit satu/beberapa data hari libur relation dengan company
***
### 13. Request
***
**HTTP METHOD**: GET

**URI**: /request

**SERVICE**: RequestService

**SERVICE METHOD**: findAll()

**REQUEST BODY**: -

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST

**DESC**: Mengambil seluruh data request
***
**HTTP METHOD**: GET

**URI**: /request/{status}

**SERVICE**: RequestService

**SERVICE METHOD**: findByStatus(String status)

**REQUEST BODY**: -

**RESPONSE BODY**: screenshot

**STATUS CODE**: 200 OK, 400 BAD REQUEST

**DESC**: Mengambil data request berdasarkan status
***
**HTTP METHOD**: POST

**URI**: /request

**SERVICE**: ApprovalService

**SERVICE METHOD**: insert(Request request)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: Data berhasil disimpan, ...

**STATUS CODE**: 201 CREATED, 400 BAD REQUEST

**DESC**: Menyimpan data request baru
***
**HTTP METHOD**: PATCH

**URI**: /request/{status}

**SERVICE**: RequestService

**SERVICE METHOD**: proses(Request request, String putusan)

**REQUEST BODY**: screenshot

**RESPONSE BODY**: Data berhasil dirubah, ...

**STATUS CODE**: 200 OK, 400 BAD REQUEST

**DESC**: Merubah data request
***
### 14. attendee
**HTTP METHOD**: POST

**URI**: /user/absen

**SERVICE**: AttendeeService

**SERVICE METHOD**: saveAbsen(Absen, UserCompany)

**REQUEST BODY**: 
{
    "kode":"kode geo-location"
}

**RESPONSE BODY**: "Berhasil!"

**STATUS CODE**: 200 OK, 400 BAD REQUEST, etc

**DESC**: Melakukan Absen berdasarkan user yang login
***
### 15. reporting

COMPANY