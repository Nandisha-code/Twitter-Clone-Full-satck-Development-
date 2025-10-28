# TO intialize our frontend use
npm create vite@latest .   ->under frontend

# For Backend (Under root)
->  npm init -y
->  npm install express mongoose jsonwebtoken bcryptjs dotenv cors cookie-parser cloudinary
->  npm i -D nodemon

# setup server.js file intialize the backend 
import express from "express";    -> example 
const app=express();
app.get("/",(req,res)=>{
    res.send("Server is ready");
})
app.listen(8000,()=>{
    console.log("server is ruuing on port 8000");
})

## setup database 
5nQlpjtgOnoHe6Ry