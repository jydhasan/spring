# Spring Boot + Supabase + Vue নোট

**ডেটার পথ:** Vue (5173) → Spring Boot (8080) → Supabase PostgreSQL

## Supabase Connection
```
spring.datasource.url=jdbc:postgresql://aws-1-ap-southeast-2.pooler.supabase.com:5432/postgres?sslmode=require
spring.datasource.username=postgres.wxvejbfaxsenufndgsqq
spring.datasource.password= your password

spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.minimum-idle=1

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## ১. Dependencies (`pom.xml`)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

## ২. Database কানেকশন (`application.properties`)

```properties
spring.datasource.url=jdbc:postgresql://<POOLER-HOST>:5432/postgres?sslmode=require
spring.datasource.username=postgres.<PROJECT-REF>
spring.datasource.password=${DB_PASSWORD}

spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.minimum-idle=1

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

পাসওয়ার্ড কোডে বা Git এ রাখবেন না।

```powershell
# PowerShell
$env:DB_PASSWORD='your-password'
.\mvnw spring-boot:run
```

```bat
:: Command Prompt (cmd)
set DB_PASSWORD=your-password
mvnw spring-boot:run
```

## ৩. Java ফাইল (`com.example.demo`)

**`Student.java`**

```java
package com.example.demo;

import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;
    private String course;

    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getCourse() { return course; }
    public void setCourse(String course) { this.course = course; }
}
```

**`StudentRepository.java`**

```java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

**`StudentController.java`**

```java
package com.example.demo;

import java.util.List;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/students")
public class StudentController {

    private final StudentRepository repo;

    public StudentController(StudentRepository repo) {
        this.repo = repo;
    }

    @GetMapping
    public List<Student> all() {
        return repo.findAll();
    }

    @PostMapping
    public Student create(@RequestBody Student student) {
        return repo.save(student);
    }

    @DeleteMapping("/{id}")
    public void delete(@PathVariable Long id) {
        repo.deleteById(id);
    }
}
```

## ৪. Postman টেস্ট

| কাজ | Method | URL |
|---|---|---|
| সব ডেটা দেখা | GET | `http://localhost:8080/api/students` |
| যোগ করা | POST | `http://localhost:8080/api/students` |
| মুছে ফেলা | DELETE | `http://localhost:8080/api/students/{id}` |

POST এর Body (raw → JSON):

```json
{
  "name": "Rahim",
  "email": "rahim@example.com",
  "course": "Computer Science"
}
```

## ৫. Vue অংশ

**`vite.config.ts`** এর `defineConfig` এর ভেতরে যোগ করুন:

```ts
server: {
  proxy: {
    '/api': 'http://localhost:8080',
  },
},
```

**`src/App.vue`**

```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Student {
  id: number
  name: string
  email: string
  course?: string
}

const students = ref<Student[]>([])
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const res = await fetch('/api/students')
    if (!res.ok) throw new Error(`Server error: ${res.status}`)
    students.value = await res.json()
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'ডেটা লোড হয়নি'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <h1>Students</h1>
  <p v-if="loading">লোড হচ্ছে...</p>
  <p v-else-if="error">{{ error }}</p>
  <p v-else-if="students.length === 0">কোনো ডেটা নেই</p>
  <table v-else border="1" cellpadding="8">
    <thead>
      <tr><th>ID</th><th>Name</th><th>Email</th><th>Course</th></tr>
    </thead>
    <tbody>
      <tr v-for="s in students" :key="s.id">
        <td>{{ s.id }}</td>
        <td>{{ s.name }}</td>
        <td>{{ s.email }}</td>
        <td>{{ s.course ?? '-' }}</td>
      </tr>
    </tbody>
  </table>
</template>
```

চালানো: আগে Spring Boot, তারপর Vue ফোল্ডারে `npm run dev`, এরপর `http://localhost:5173`।

## ৬. সাধারণ সমস্যা

| Error | সমাধান |
|---|---|
| `password authentication failed` | username পুরোটা দিন: `postgres.<PROJECT-REF>` |
| `null value in column "course"` | Entity তে `course` ফিল্ড যোগ করে ডেটা পাঠান |
| `ECONNREFUSED` | Spring Boot চালু আছে কিনা দেখুন |
| `404` | URL ও ক্লাসের package ঠিক আছে কিনা দেখুন |
| `415` | Postman এ Body টাইপ JSON করুন |

## নিরাপত্তা

- Supabase এ `students` টেবিলের **RLS enable** রাখুন।
- এই API তে কোনো login নেই, তাই এভাবে অনলাইনে deploy করবেন না।
