

joblet.ai

- next.js
- supabase
	- postgres
- auth
- edge function
- rls 
	- row level security 
		- company_id --> rest and 

- feature 
	- chat bot ( job GPT )
		- search jobs 
		- 
	- resume opt. 
	- job altert 
		- similar 
	- job near me 
		- x only 5 mile and 10 mile 
	- referral give out 


chat bot 
500 $ 
4200 $ 

- traffic 
	- x --> 10x 
- cloudwatch
- database 


ATS optimizaer 

takes resume --> feedback 

- full rag pipeline

submited --> 

role experince --> prompt 


- find role 
	- agent 
		- databased 
			- role, exp


RAG pipeline

- memory 
	- mem0 

BM25 


---

- job alert 
	- parameter
		- set altert

inc -> 
python
remote 
banglore 


50k -> save altert 

50k * 3 


10k jobs new jobs 

8 job live 


filter ( jobs, user)


1 hour 

user 
- enabled alter


alter table 
- pyton



content table
- content value
- canten field 


use_skill table 

- content_value : id 
- content_feield: 


cloud --> 2 
aws --> 5 
language --> 3 
python ---> 4 


where 
	con

supabase
- hash pawword

congnito 
- hash


---


company A
recruiter 

compan B
candite 


by defult 
tenant=1


----


```javascript
// app/api/resume/upload-url/route.ts   (Next.js App Router)
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { NextResponse } from "next/server";

const s3 = new S3Client({ region: "us-east-1" });

export async function POST(req: Request) {
  const { fileName, contentType, userId } = await req.json();

  const command = new PutObjectCommand({
    Bucket: process.env.RESUME_BUCKET,
    Key: resumes/${fileName},
    ContentType: contentType,
  });

  const url = await getSignedUrl(s3, command, { expiresIn: 30 });

  return NextResponse.json({ url });
}

// components/ResumeUploader.tsx "use client";
import { useState } from "react";

export default function ResumeUploader() {
  const [status, setStatus] = useState("");

  async function handleUpload(file: File) {
    setStatus("Uploading...");

    const res = await fetch("/api/resume/upload-url", {
      method: "POST",
      body: JSON.stringify({
        fileName: file.name,
        contentType: file.type,
        userId: localStorage.getItem("userId"),
      }),
    });
    const { url } = await res.json();

    try {
      const res = await fetch(url, { 
        method: "POST",
        body: file,
      });
      // check status code raise expecption
      setStatus("Upload successful!");
    } catch (e) {
      console.log(e);
    }
  }
puto
  return <input type="file" onChange={(e) => handleUpload(e.target.files![0])} />;
}
```

nidhi 