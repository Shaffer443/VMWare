Para liberar o acesso via **SSH no ESXi** e poder transferir arquivos (como a ISO do Mint), siga estes passos:

---

### ✅ **1. Ativar SSH pelo vSphere/ESXi Host Client**

1. No painel do ESXi, clique em **Host** (ou no nome do servidor).
2. Vá em **Manage → Services**.
3. Procure por **TSM-SSH** (ou apenas SSH).
4. Clique em **Start** (ou **Start and Stop with Host** para deixar permanente).

   * Se quiser que o SSH inicie automaticamente com o ESXi, configure para **Start and stop with host**.

---

### ✅ **2. Testar acesso SSH**

No seu computador, abra um terminal ou **Prompt de Comando (CMD)**:

```bash
ssh root@<IP_do_ESXi>
```

Exemplo:

```bash
ssh root@10.0.0.121
```

Digite a senha do **root** quando solicitado.

Se entrar, está liberado.

---

### ✅ **3. Enviar arquivo ISO via SCP**

Agora, use o **SCP** (ou **WinSCP** no Windows, se preferir interface gráfica):

```bash
scp /caminho/para/LinuxMint.iso root@10.0.0.121:/vmfs/volumes/datastore1/Mint/
```

Explicando:

* `/caminho/para/LinuxMint.iso` → caminho do arquivo ISO no seu PC
* `root@10.0.0.121` → usuário e IP do ESXi
* `/vmfs/volumes/datastore1/Mint/` → pasta no datastore (você pode criar a pasta pelo ESXi antes)

---

### ✅ **4. Verificar no ESXi**

Depois do upload:

* No **Datastore Browser**, clique em **Refresh**.
* A ISO aparecerá na pasta.
* Ao criar a VM, selecione essa ISO como **CD/DVD Drive → Datastore ISO file**.

---

⚠ **IMPORTANTE:** Se não conseguir transferir porque o SCP não está disponível, instale o **WinSCP** (Windows) ou use `scp` no Linux.

---

Quer que eu te mande **os comandos completos para:**
✅ Ativar SSH pelo console ESXi (caso não consiga pela interface web)
✅ Fazer upload com `scp` **e** exemplo usando **WinSCP**?
