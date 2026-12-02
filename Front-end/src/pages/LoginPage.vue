<script setup>
</script>
<template>
    <div class="conteiner">
        <div class="side-hero">
            <div class="hero-text-conteiner">
                <h2>Moedinha</h2>
                <h1>Seu dinheiro, sem mistério.</h1>
                <p>Registre gastos, organize por categoria e acompanhe suas metas do mês.</p>
            </div>
        </div>
        <div class="side-login">
            <div class="login-conteiner">
                <p class="login-header">Entrar</p>
                <form action="">
                    <div>
                        <label for="login-input">Login</label>
                        <input type="text" id="login-input" placeholder="voce@email.com">
                    </div>
                    <div>
                        <label for="password-input">Senha</label>
                        <input type="text" id="password-input" placeholder="Sua senha">
                    </div>
                    <button type="submit">Entrar</button>

                </form>
                <div class="footer-text-conteiner">
                    <p class="login-footer">Novo por aqui?</p>
                    <p class="login-footer-link"><a href="">Criar conta</a></p>
                </div>
            </div>
        </div>
    </div>
</template>
<style scoped>
* {
    padding: 0;
    margin: 0;
    box-sizing: border-box;
}

.side-hero {
    background-color: #1D795C;
    height: 100vh;
    flex: 1.2;
    display: flex;
    align-items: center;
}

.side-hero h2,
p,
h1 {
    color: #F7F8F6;
}

.side-hero h2 {
    font-weight: bold;
    margin-bottom: 19px;
    font-size: 32px;
}

.side-hero h1 {
    margin-bottom: 22px;
    font-size: 56px;
}

.side-hero p {
    font-size: 24px;
}

.hero-text-conteiner {
    margin: 0 0 0 80px;
    width: 483px;
}

.side-login {
    flex: 1;
    height: 100vh;
    background-color: #F7F8F6;
    display: flex;
    align-items: center;
    justify-content: center;
}

.side-login label {
    font-size: 18px;
    font-weight: bold;
}

.conteiner {
    display: flex;
    width: 100%;
    min-height: 100vh;
}

.login-conteiner {
    width: min(500px, 90%);
    height: 438px;
    border-radius: 20px;
    background-color: #fff;
}

.login-conteiner .login-header {
    color: black;
    font-size: 36px;
    font-weight: bold;
    margin: 32px 0 23px 0;
}

.login-conteiner input {
    height: 55px;
    width: min(480px, 88%);
    border-radius: 13px;
    padding-left: 16px;
    font-size: 20px;
    border: solid 2px #BAC4BF;
    
}

.login-conteiner form label {
    display: block;
    margin-bottom: 7px;
}

.login-conteiner button {
    height: 55px;
    width: min(480px, 88%);
    border-radius: 13px;
    background-color: #1D795C;
    color: white;
    font-size: 20px;
    font-weight: bold;
}
.footer-text-conteiner{
    display: flex;
    flex-direction: row;
    justify-content: center;
    gap: 7px;
    font-size: 18px;
    margin-top: 25px;
}
.login-footer-link a{
    color: #1D795C;
    font-weight: bold;
}
.footer-text-conteiner .login-footer{
    color: black;
}
.login-conteiner .login-header,
input,
label,
button,.footer-text-conteiner{
    margin-left: 30px;
}

form {
    display: flex;
    flex-direction: column;
    gap: 24px;
}
</style>