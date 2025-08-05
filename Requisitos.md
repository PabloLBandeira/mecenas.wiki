## 1. Requisitos Funcionais (RF)  

### **RF01 - Gerenciamento de Usuários**  
- **RF01.1**: Cadastro de perfis (clientes e artistas) com: nome, e-mail, senha e role.  
- **RF01.2**: Login/logout com autenticação.  
- **RF01.3**: Edição de perfil (apenas pelo dono).  

### **RF02 - Perfis de Artistas**  
- **RF02.1**: Upload de obras (imagem, título, descrição, tags, preço).  
- **RF02.2**: Galeria pública de obras.
- **RF02.3**: Clientes podem comentar em obras.  
- **RF02.3**: Exclusão/edição de obras (apenas pelo artista).  

### **RF03 - Mural de Pedidos**  
- **RF03.1**: Clientes podem publicar pedidos (título, descrição, estilo de arte, orçamento).  
- **RF03.2**: Artistas podem comentar em pedidos (propostas ou dúvidas).  
- **RF03.3**: Exclusão/edição de pedidos (apenas pelo cliente).  

### **RF05 - Interações**  
- **RF05.1**: Comentários públicos em obras e pedidos.  

### RF06 - Privilégios de admin: 
- **RF06.1**: admins podem editar e/ou excluir pedidos no mural dos clientes, obras nas galerias dos artistas e perfis de usuários.
- **RF06.2**: admins podem suspender pedidos, obras e usuários que não se infrinjam alguma regra, norma ou lei.

---

## 2. Requisitos Não Funcionais (RNF)  

### **RNF01 - Desempenho**  
- **RNF01.1**: Tempo de carregamento máximo de 2s para páginas críticas (home, galeria).  

### **RNF02 - Segurança**  
- **RNG02.1**: Dados sensíveis (senhas) armazenados com criptografia.  
- **RNG02.2 Proteção**: contra XSS e SQL Injection.  

### **RNF03 - Escalabilidade**  
- **RNG03.1**: Suporte a 300 usuários simultâneos (planejamento inicial).  

### **RNF04 - Usabilidade**  
- **RNG04.1**: Interface responsiva (mobile/desktop).  
- **RNG04.2**: Acessibilidade (WCAG nível A).  

### **RNF05 - Disponibilidade**  
- **RNG05.1**: Uptime de 99.5% (exceção: manutenções agendadas).