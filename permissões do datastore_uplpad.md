Se o SSH já está funcionando e mesmo assim não consegue fazer upload via navegador, o problema pode estar em **permissões do datastore** ou **travamento do serviço do ESXi**.

Vou te passar como verificar e corrigir:

---

### ✅ **1. Verificar permissões do diretório no ESXi**

1. Conecte via SSH no ESXi:

   ```bash
   ssh root@10.0.0.121
   ```
2. Vá até o datastore:

   ```bash
   cd /vmfs/volumes/datastore1
   ```
3. Liste as permissões:

   ```bash
   ls -lh
   ```

   * Procure a pasta onde está tentando subir a ISO (ex.: `Mint`).
4. Dentro da pasta:

   ```bash
   cd Mint
   ls -lh
   ```

   **O dono precisa ser `root root`** com permissões `rwx`.

Se não estiver correto:

```bash
chown root:root Mint
chmod 755 Mint
```

---

### ✅ **2. Reiniciar serviços de gerenciamento (corrige bloqueios de upload)**

Ainda no SSH:

```bash
/etc/init.d/hostd restart
/etc/init.d/vpxa restart
```

Esses comandos reiniciam os serviços da interface web do ESXi (não desligam as VMs).

Depois disso, tente de novo o upload via navegador.

---

### ✅ **3. Verificar se o datastore não está com modo somente leitura**

Execute:

```bash
esxcli storage filesystem list
```

Veja se o `datastore1` está como:

```
Mounted: true
Access: read/write
```

Se aparecer `read-only`, algo está errado no armazenamento.

---

### ✅ **4. Método alternativo (forçando via SCP)**

Se mesmo assim o upload pelo navegador não funcionar, você pode usar **SCP diretamente**:

```bash
scp /caminho/para/LinuxMint.iso root@10.0.0.121:/vmfs/volumes/datastore1/Mint/
```

Depois confira:

```bash
ls -lh /vmfs/volumes/datastore1/Mint/
```

---

❓ Quer que eu te passe **os comandos para corrigir permissões automaticamente em todas as pastas do datastore**?
Ou prefere que eu te mande um **passo a passo para montar a VM usando a ISO que você enviar via SCP**?
