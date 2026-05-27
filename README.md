# cria-o-de-um-login
Login


import tkinter

 

janela = tkinter.Tk()

janela.geometry("500x300")

 

def clique():

    print("Fazer login")

 

 

texto = tkinter.Label(text="Fazer Login")

texto.pack(padx=10, pady=10)

 

botao = tkinter.Button(text="Login", command=clique)

botao.pack(padx=10, pady=10)

 

 

 

janela.mainloop()

import customtkinter

 

 

customtkinter.set_appearance_mode("dark")

customtkinter.set_default_color_theme("dark-blue")

 

 

janela = customtkinter.CTk()

janela.geometry("500x300")

 

def clique():

    print("Fazer login")

 

texto = customtkinter.CTkLabel(janela, text="Fazer Login")

texto.pack(padx=10, pady=10)

 

email = customtkinter.CTkEntry(janela,placeholder_text="Seu E-mail")

email.pack(padx=10, pady=10)

 

senha = customtkinter.CTkEntry(janela,placeholder_text="Senha", show="*")

senha.pack(padx=10, pady=10)

 

checkbox = customtkinter.CTkCheckBox(janela, text="Lembrar Login")

checkbox.pack(padx=10, pady=10)

 

 

 

botao = customtkinter.CTkButton(janela, text="Login", command=clique)

botao.pack(padx=10, pady=10)

 

 

 

 

janela.mainloop()