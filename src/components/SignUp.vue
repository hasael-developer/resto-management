<template>
    <img class="logo" src="../assets/resto-logo.png" /> 
    <h1 id="signUp">Sign Up</h1>
    <div class="register">
        <input type="text" placeholder="Enter Name" v-model="name"/>
        <input type="text" placeholder="Enter e-mail" v-model="email"/>
        <input type="password" placeholder="Enter passowrd" v-model="password"/>
        <button v-on:click="signUp()">Sign Up</button>

    </div>
</template>

<script>
    import axios from 'axios';

    export default {
        name : 'SignUp',
        data() {
            return{
                name:'',
                email:'',
                password:''
            };
        },
        methods: {
            async signUp(){

               let result = await axios.post("http://localhost:3000/users", {
                    name:       this.name,
                    email:      this.email,
                    password:   this.password,
               });

               console.warn(result);
               if(result.status==201) {
                    alert("sign-up done");
                    localStorage.setItem("user-info", JSON.stringify(result.data) )
               }
            }
        },
    }
</script>

<style scoped>
#signUp {   
    margin-left: 580px; 
}

.logo {
    width: 200px; 
    height: 200px; 
     margin-left: 530px;
}
.register input{
    width: 300px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
}

.register button {
    width: 320px;
    height: 40px;
    border: 1px solid skyblue;
    background: skyblue;
    color: #fff;
    cursor: pointer;
    margin-left: 485px;
}


</style>