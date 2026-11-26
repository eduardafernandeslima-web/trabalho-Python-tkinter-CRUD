import sqlite3
import tkinter as tk
from tkinter import ttk, messagebox

BANCO = 'imobiliaria.db'

# ================= BANCO DE DADOS =================

def conectar():
    return sqlite3.connect(BANCO)

def criar_tabela():
    conexao = conectar()
    cursor = conexao.cursor()
    cursor.execute('''
    CREATE TABLE IF NOT EXISTS imoveis (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        tipo TEXT NOT NULL,
        finalidade TEXT NOT NULL,
        endereco TEXT NOT NULL,
        cidade TEXT NOT NULL,
        quartos INTEGER NOT NULL,
        area REAL NOT NULL,
        preco REAL NOT NULL,
        status TEXT NOT NULL
    )
    ''')
    conexao.commit()
    conexao.close()

def cadastrar_imovel(tipo, finalidade, endereco, cidade, quartos, area, preco, status):
    conexao = conectar()
    cursor = conexao.cursor()
    cursor.execute('''
    INSERT INTO imoveis (tipo, finalidade, endereco, cidade, quartos, area, preco, status)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?)
    ''', (tipo, finalidade, endereco, cidade, quartos, area, preco, status))
    conexao.commit()
    conexao.close()

def listar_imoveis():
    conexao = conectar()
    cursor = conexao.cursor()
    cursor.execute('SELECT * FROM imoveis')
    imoveis = cursor.fetchall()
    conexao.close()
    return imoveis

def atualizar_imovel(id, tipo, finalidade, endereco, cidade, quartos, area, preco, status):
    conexao = conectar()
    cursor = conexao.cursor()
    cursor.execute('''
    UPDATE imoveis
    SET tipo = ?, finalidade = ?, endereco = ?, cidade = ?, quartos = ?, area = ?, preco = ?, status = ?
    WHERE id = ?
    ''', (tipo, finalidade, endereco, cidade, quartos, area, preco, status, id))
    conexao.commit()
    conexao.close()

def excluir_imovel(id):
    conexao = conectar()
    cursor = conexao.cursor()
    cursor.execute('DELETE FROM imoveis WHERE id = ?', (id,))
    conexao.commit()
    conexao.close()

# ================= INTERFACE =================

def listar_na_tabela():
    for item in tabela.get_children():
        tabela.delete(item)
    for imovel in listar_imoveis():
        tabela.insert("", tk.END, values=imovel)

def limpar_campos():
    for campo in entradas:
        campo.delete(0, tk.END)
    tabela.selection_remove(tabela.selection())

def obter_valores():
    return [campo.get().strip().replace("'", "''") for campo in entradas]

def validar_numeros(quartos, area, preco):
    try:
        quartos = int(quartos)
        area = float(area)
        preco = float(preco)
        if quartos < 0 or area < 0 or preco < 0:
            messagebox.showerror("Erro", "Quartos, área e preço devem ser valores positivos.")
            return None
        return quartos, area, preco
    except ValueError:
        messagebox.showerror("Erro", "Quartos deve ser inteiro; área e preço devem ser números válidos.")
        return None

def cadastrar():
    tipo, finalidade, endereco, cidade, quartos, area, preco, status = obter_valores()
    if not all([tipo, finalidade, endereco, cidade, quartos, area, preco, status]):
        messagebox.showerror("Erro", "Todos os campos devem ser preenchidos.")
        return
    numeros = validar_numeros(quartos, area, preco)
    if not numeros:
        return
    quartos, area, preco = numeros
    cadastrar_imovel(tipo, finalidade, endereco, cidade, quartos, area, preco, status)
    limpar_campos()
    listar_na_tabela()

def selecionar(event):
    item = tabela.selection()
    if not item:
        return
    dados = tabela.item(item[0], 'values')
    for campo, valor in zip(entradas, dados[1:]):
        campo.delete(0, tk.END)
        campo.insert(0, valor)

def atualizar():
    item = tabela.selection()
    if not item:
        messagebox.showerror("Erro", "Selecione um imóvel para atualizar.")
        return
    id_imovel = tabela.item(item[0], 'values')[0]
    tipo, finalidade, endereco, cidade, quartos, area, preco, status = obter_valores()
    if not all([tipo, finalidade, endereco, cidade, quartos, area, preco, status]):
        messagebox.showerror("Erro", "Todos os campos devem ser preenchidos.")
        return
    numeros = validar_numeros(quartos, area, preco)
    if not numeros:
        return
    quartos, area, preco = numeros
    atualizar_imovel(id_imovel, tipo, finalidade, endereco, cidade, quartos, area, preco, status)
    limpar_campos()
    listar_na_tabela()

def excluir():
    item = tabela.selection()
    if not item:
        messagebox.showerror("Erro", "Selecione um imóvel para excluir.")
        return
    id_imovel = tabela.item(item[0], 'values')[0]
    excluir_imovel(id_imovel)
    limpar_campos()
    listar_na_tabela()

# ================= JANELA =================

janela = tk.Tk()
janela.title("Cadastro de Imóveis - Imobiliária Fênix")
janela.geometry("950x500")

labels = ["Tipo:", "Finalidade:", "Endereço:", "Cidade:",
          "Quartos:", "Área (m²):", "Preço:", "Status:"]
entradas = []

for i, texto in enumerate(labels):
    tk.Label(janela, text=texto).grid(row=i, column=0, padx=5, pady=5)
    entrada = tk.Entry(janela)
    entrada.grid(row=i, column=1, padx=5, pady=5)
    entradas.append(entrada)

entrada_tipo, entrada_finalidade, entrada_endereco, entrada_cidade, \
entrada_quartos, entrada_area, entrada_preco, entrada_status = entradas

frame_botoes = tk.Frame(janela)
frame_botoes.grid(row=8, column=0, columnspan=2, pady=10)

tk.Button(frame_botoes, text="Cadastrar", command=cadastrar).pack(side=tk.LEFT, padx=5)
tk.Button(frame_botoes, text="Atualizar", command=atualizar).pack(side=tk.LEFT, padx=5)
tk.Button(frame_botoes, text="Excluir", command=excluir).pack(side=tk.LEFT, padx=5)
tk.Button(frame_botoes, text="Limpar Campos", command=limpar_campos).pack(side=tk.LEFT, padx=5)

colunas = ("ID", "Tipo", "Finalidade", "Endereço", "Cidade",
           "Quartos", "Área", "Preço", "Status")
tabela = ttk.Treeview(janela, columns=colunas, show="headings")

for col in colunas:
    tabela.heading(col, text=col)
    tabela.column(col, width=100, anchor=tk.CENTER)

tabela.column("ID", width=50)
tabela.column("Endereço", width=180)

tabela.grid(row=9, column=0, columnspan=2, padx=10, pady=10)
tabela.bind("<<TreeviewSelect>>", selecionar)

criar_tabela()
listar_na_tabela()

janela.mainloop()