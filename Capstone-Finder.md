This page explains in detail the workflow for the **Capstone Finder** project.

## Detailed Workflow

### Student Signup
- Student signs in using pesuacademy credentials, using `pesu-auth`, either directly or through `pesu-oauth`.
- The student's **srn**, **name**, **campus**, **course**, **branch**, **email** and **phone** are fetched from the API.
- The student then enters **cgpa**, **gender** and **bio**, and optionally uploads a **resume**.
- All the fetched/entered details are stored as follows:

```prisma
model Student  {
  srn      String @id @unique
  name     String
  campus   String
  course   String
  branch   String
  email    String @unique
  phone    String @unique
  cgpa     Float
  gender   String
  bio      String?
  resume   String?
}
```


### Searching
- Student specifies the required filters, namely **campus**, **course**, **branch**, **cgpa range**, and **gender**.
- The student list is filtered based on the filters specified.
- Student can choose a profile, read the bio, and view the resume.
- If the student is interested in the profile, they can click on the **Connect** button, and send a connection request with a 50 word message.
- On clicking the **Connect** button, a connection request is made as follows:
```prisma
model ConnectionRequest {
  id        String @id @unique
  from      Student @relation(fields: [fromSrn], references: [srn])
  fromSrn   String
  to        Student @relation(fields: [toSrn], references: [srn])
  toSrn     String
  message   String?
  status    String @default("pending")
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Connecting
- Student can view all connection requests, and accept or reject them.
- If the student accepts the connection request, the contact details of each other are shown.
- Students can then contact each other through the contact details.