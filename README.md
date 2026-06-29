## NextJS API---> Passing JWT Verification Identity from Proxy

### Pass JWT Identity to API Route
![](https://imgur.com/T1VF7R4.png)

### proxy.ts
```bash
import { jwtVerify } from "jose";
import { NextRequest, NextResponse } from "next/server";



export async function proxy(request:NextRequest) {
    
    if (request.nextUrl.pathname.startsWith('/api/profile')) {
        
        // verify token
        try {
            
            const reqHeader = new Headers(request.headers);
            const Token = reqHeader.get('token');

            if (!Token) {
                return NextResponse.json(
                    {status: "Fail", message: "No token provided"},
                    {status: 401}
                )
            }

            const Key = new TextEncoder().encode(process.env.JWT_KEY);
            const decoded = await jwtVerify(Token, Key);

            const userName = decoded.payload.userName as string;
            reqHeader.set('userName', userName)

            return NextResponse.next({
                request: { headers: reqHeader }
            });
        } catch (error) {
            console.error("User unauthenticated:", error)
            return NextResponse.json(
                {status: "Fail", message: "Unauthorized user!"},
                {status: 401}
            )
        }
    }
    return NextResponse.next();
}
```

### /api/profile
```bash
import { headers } from "next/headers";
import { NextRequest, NextResponse } from "next/server";



export async function POST(request:NextRequest) {
    
    const head = await headers();
    const userName = head.get('userName')

    return NextResponse.json(
        {status: "success", message: userName},
        {status: 200}
    )
}
```
---
