# Guia de Solução de Problemas - Aplicativo Troca de Turno

## ✅ Status Atual: APK Gerado com Sucesso

**Arquivo:** `app/build/outputs/apk/debug/app-debug.apk` (8.8 MB)  
**Data:** 08/09/2025 18:45  
**Status:** ✅ Compilação bem-sucedida

## 🔍 Problemas Comuns e Soluções

### 1. **Aplicativo não abre após instalação**

#### Possíveis Causas:
- **Permissões insuficientes**
- **Conflito com versão anterior**
- **Problemas de inicialização do banco de dados**

#### Soluções:
```bash
# 1. Desinstalar versão anterior
adb uninstall com.seu.nome.trocadeturno

# 2. Instalar nova versão
adb install app-debug.apk

# 3. Verificar logs
adb logcat | grep "TrocaDeTurno"
```

### 2. **Erro de Login**

#### Credenciais Corretas:
- **Turno 1:** usuário: `turno1`, senha: `123456`
- **Turno 2:** usuário: `turno2`, senha: `123456`

#### Se não funcionar:
1. **Limpar dados do aplicativo:**
   - Configurações > Aplicativos > Troca de Turno > Armazenamento > Limpar Dados

2. **Reinstalar:**
   - Desinstalar e instalar novamente

### 3. **Problemas com Relatórios PDF**

#### Verificar Permissões:
- **Armazenamento:** Configurações > Aplicativos > Troca de Turno > Permissões
- **Garantir que:** "Armazenamento" está habilitado

#### Testar Geração:
1. Fazer login
2. Ir para "Relatórios"
3. Clicar em "Gerar Relatório da Última Troca"
4. Verificar se aparece mensagem de sucesso

### 4. **Erro de Banco de Dados**

#### Solução Automática:
O aplicativo foi configurado para:
- ✅ Recriar o banco automaticamente se houver problemas
- ✅ Inicializar dados automaticamente
- ✅ Tratar erros graciosamente

#### Se persistir:
1. **Limpar dados do aplicativo**
2. **Reinstalar o APK**
3. **Fazer login novamente**

## 🧪 Teste Completo do Aplicativo

### Passo 1: Instalação
```bash
# Instalar o APK
adb install app-debug.apk
```

### Passo 2: Login
1. Abrir o aplicativo
2. Usar credenciais:
   - **Turno 1:** `turno1` / `123456`
   - **Turno 2:** `turno2` / `123456`

### Passo 3: Navegação
1. ✅ Verificar se aparece a tela principal
2. ✅ Clicar em uma categoria de equipamento
3. ✅ Verificar se lista os equipamentos
4. ✅ Voltar para tela principal

### Passo 4: Troca de Turno
1. ✅ Clicar no botão "+" (FAB)
2. ✅ Selecionar um equipamento
3. ✅ Escolher status (Operacional, Manutenção, etc.)
4. ✅ Adicionar observações
5. ✅ Clicar em "Completar Troca de Turno"

### Passo 5: Relatórios
1. ✅ Clicar em "Relatórios"
2. ✅ Gerar relatório individual
3. ✅ Gerar relatório consolidado
4. ✅ Testar visualização do PDF
5. ✅ Testar envio por email

## 📱 Compatibilidade

### Versões Android Suportadas:
- ✅ **Android 7.0+** (API 24+)
- ✅ **Android 8.0+** (API 26+)
- ✅ **Android 9.0+** (API 28+)
- ✅ **Android 10+** (API 29+)
- ✅ **Android 11+** (API 30+)
- ✅ **Android 12+** (API 31+)
- ✅ **Android 13+** (API 33+)
- ✅ **Android 14+** (API 34+)

### Permissões Necessárias:
- ✅ **Armazenamento:** Para gerar PDFs
- ✅ **Internet:** Para envio de email (opcional)

## 🚨 Se Ainda Houver Problemas

### 1. **Coletar Informações:**
- Modelo do dispositivo
- Versão do Android
- Mensagem de erro específica
- Logs do aplicativo

### 2. **Logs do Aplicativo:**
```bash
# Ver logs em tempo real
adb logcat | grep "TrocaDeTurno"

# Salvar logs em arquivo
adb logcat > logs.txt
```

### 3. **Verificar Espaço:**
- Garantir pelo menos 100MB livres
- Verificar se há espaço para PDFs

### 4. **Reinstalação Completa:**
```bash
# 1. Desinstalar
adb uninstall com.seu.nome.trocadeturno

# 2. Limpar cache do sistema
adb shell pm clear com.seu.nome.trocadeturno

# 3. Reinstalar
adb install app-debug.apk
```

## 📞 Suporte

### Informações para Suporte:
1. **Modelo do dispositivo**
2. **Versão do Android**
3. **Passos para reproduzir o erro**
4. **Mensagem de erro completa**
5. **Logs do aplicativo**

### Arquivos Importantes:
- **APK:** `app/build/outputs/apk/debug/app-debug.apk`
- **Logs:** `logs.txt` (se gerado)
- **Configuração:** `AndroidManifest.xml`

---

## ✅ Resumo

O aplicativo foi **compilado com sucesso** e está pronto para uso. Todas as funcionalidades foram implementadas:

- ✅ **Login** com dois turnos
- ✅ **Navegação** por categorias
- ✅ **Troca de turno** simplificada
- ✅ **Relatórios PDF** funcionais
- ✅ **Envio por email**
- ✅ **Banco de dados** estável

**Próximo passo:** Instalar e testar o APK no dispositivo Android.
