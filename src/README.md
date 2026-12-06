import React, { useEffect, useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  FlatList,
  ActivityIndicator,
  Alert,
  SafeAreaView,
  StatusBar,
  Platform,
} from 'react-native';

// ---------------------------------------------------------------------------
// 1) COLE AQUI A CONFIG DO SEU PROJETO FIREBASE (a mesma do console)
// ---------------------------------------------------------------------------
const firebaseConfig = {
  apiKey: 'SUA_API_KEY',
  authDomain: 'SEU_PROJETO.firebaseapp.com',
  projectId: 'SEU_PROJETO',
  storageBucket: 'SEU_PROJETO.firebasestorage.app',
  messagingSenderId: '000000000000',
  appId: '1:000000000000:web:xxxxxxxxxxxxxxxx',
};

// ---------------------------------------------------------------------------
// Firebase via API REST (o Snack não consegue empacotar o SDK do Firebase)
// ---------------------------------------------------------------------------
const API_KEY = firebaseConfig.apiKey;
const PROJECT_ID = firebaseConfig.projectId;
const AUTH_URL = 'https://identitytoolkit.googleapis.com/v1';
const FS_URL = `https://firestore.googleapis.com/v1/projects/${PROJECT_ID}/databases/(default)/documents`;

async function post(url, body, token) {
  const headers = { 'Content-Type': 'application/json' };
  if (token) headers.Authorization = `Bearer ${token}`;
  const res = await fetch(url, { method: 'POST', headers, body: JSON.stringify(body) });
  const data = await res.json();
  if (!res.ok) {
    const err = new Error('firebase');
    err.code = (data && data.error && data.error.message) || '';
    err.status = res.status;
    throw err;
  }
  return data;
}

async function cadastrarUsuario(nome, email, senha) {
  const d = await post(`${AUTH_URL}/accounts:signUp?key=${API_KEY}`, {
    email,
    password: senha,
    returnSecureToken: true,
  });
  await post(`${AUTH_URL}/accounts:update?key=${API_KEY}`, {
    idToken: d.idToken,
    displayName: nome,
    returnSecureToken: false,
  });
  return { uid: d.localId, email: d.email, displayName: nome, token: d.idToken };
}

async function entrarUsuario(email, senha) {
  const d = await post(`${AUTH_URL}/accounts:signInWithPassword?key=${API_KEY}`, {
    email,
    password: senha,
    returnSecureToken: true,
  });
  return { uid: d.localId, email: d.email, displayName: d.displayName, token: d.idToken };
}

// Soma pontos/vitórias/etc. ao jogador (cria o documento se não existir)
async function salvarJogador(user, delta) {
  const nome = `projects/${PROJECT_ID}/databases/(default)/documents/players/${user.uid}`;
  const inc = (campo, v) => ({ fieldPath: campo, increment: { integerValue: String(v || 0) } });
  await post(
    `${FS_URL}:commit`,
    {
      writes: [
        {
          update: { name: nome, fields: { name: { stringValue: user.displayName || 'Jogador' } } },
          updateMask: { fieldPaths: ['name'] },
          updateTransforms: [
            inc('points', delta.points),
            inc('wins', delta.wins),
            inc('draws', delta.draws),
            inc('losses', delta.losses),
          ],
        },
      ],
    },
    user.token
  );
}

async function buscarRanking(token) {
  const rows = await post(
    `${FS_URL}:runQuery`,
    {
      structuredQuery: {
        from: [{ collectionId: 'players' }],
        orderBy: [{ field: { fieldPath: 'points' }, direction: 'DESCENDING' }],
        limit: 20,
      },
    },
    token
  );
  return rows
    .filter((r) => r.document)
    .map((r) => {
      const f = r.document.fields || {};
      const n = (k) => Number((f[k] && f[k].integerValue) || 0);
      return {
        id: r.document.name.split('/').pop(),
        name: (f.name && f.name.stringValue) || 'Jogador',
        points: n('points'),
        wins: n('wins'),
        draws: n('draws'),
        losses: n('losses'),
      };
    });
}

// ---------------------------------------------------------------------------
// Tema: cinza + verde musgo
// ---------------------------------------------------------------------------
const C = {
  bg: '#26282a',
  card: '#34373a',
  cardLight: '#43474b',
  text: '#ececec',
  muted: '#9da1a5',
  moss: '#8a9a5b',
  mossDark: '#5f6f3b',
  danger: '#c46a5a',
};

// ---------------------------------------------------------------------------
// Componentes básicos
// ---------------------------------------------------------------------------
function Button({ title, onPress, variant = 'primary', disabled, style }) {
  const isPrimary = variant === 'primary';
  return (
    <TouchableOpacity
      onPress={onPress}
      disabled={disabled}
      activeOpacity={0.8}
      style={[
        styles.button,
        isPrimary ? styles.buttonPrimary : styles.buttonGhost,
        disabled && { opacity: 0.5 },
        style,
      ]}>
      <Text style={[styles.buttonText, !isPrimary && { color: C.moss }]}>{title}</Text>
    </TouchableOpacity>
  );
}

function Input(props) {
  return (
    <TextInput
      placeholderTextColor={C.muted}
      autoCapitalize="none"
      {...props}
      style={[styles.input, props.style]}
    />
  );
}

function errorMessage(code = '') {
  if (code.startsWith('EMAIL_EXISTS')) return 'Este e-mail já está cadastrado.';
  if (code.startsWith('INVALID_EMAIL')) return 'E-mail inválido.';
  if (code.startsWith('WEAK_PASSWORD') || code.startsWith('MISSING_PASSWORD'))
    return 'A senha deve ter pelo menos 6 caracteres.';
  if (
    code.startsWith('INVALID_LOGIN_CREDENTIALS') ||
    code.startsWith('INVALID_PASSWORD') ||
    code.startsWith('EMAIL_NOT_FOUND')
  )
    return 'E-mail ou senha incorretos.';
  if (code.startsWith('OPERATION_NOT_ALLOWED'))
    return 'Ative o login por e-mail/senha no Firebase (Authentication).';
  if (code.startsWith('TOO_MANY_ATTEMPTS')) return 'Muitas tentativas. Aguarde um pouco.';
  return 'Algo deu errado. Verifique a conexão e tente de novo.';
}

// ---------------------------------------------------------------------------
// Tela 1: Login
// ---------------------------------------------------------------------------
function LoginScreen({ goRegister, onAuth }) {
  const [email, setEmail] = useState('');
  const [senha, setSenha] = useState('');
  const [loading, setLoading] = useState(false);

  const entrar = async () => {
    if (!email || !senha) return Alert.alert('Atenção', 'Preencha e-mail e senha.');
    setLoading(true);
    try {
      onAuth(await entrarUsuario(email.trim(), senha));
    } catch (e) {
      Alert.alert('Erro', errorMessage(e.code));
      setLoading(false);
    }
  };

  return (
    <View style={styles.centered}>
      <Text style={styles.logo}>✕ ○</Text>
      <Text style={styles.title}>Jogo da Velha</Text>
      <Text style={styles.subtitle}>Entre para jogar e subir no ranking</Text>

      <View style={styles.card}>
        <Input
          placeholder="E-mail"
          keyboardType="email-address"
          value={email}
          onChangeText={setEmail}
        />
        <Input placeholder="Senha" secureTextEntry value={senha} onChangeText={setSenha} />
        {loading ? (
          <ActivityIndicator color={C.moss} style={{ marginTop: 12 }} />
        ) : (
          <Button title="Entrar" onPress={entrar} />
        )}
        <Button title="Criar conta" variant="ghost" onPress={goRegister} />
      </View>
    </View>
  );
}

// ---------------------------------------------------------------------------
// Tela 2: Cadastro
// ---------------------------------------------------------------------------
function RegisterScreen({ goLogin, onAuth }) {
  const [nome, setNome] = useState('');
  const [email, setEmail] = useState('');
  const [senha, setSenha] = useState('');
  const [loading, setLoading] = useState(false);

  const cadastrar = async () => {
    if (!nome.trim() || !email || !senha)
      return Alert.alert('Atenção', 'Preencha todos os campos.');
    setLoading(true);
    try {
      const u = await cadastrarUsuario(nome.trim(), email.trim(), senha);
      await salvarJogador(u, {});
      onAuth(u);
    } catch (e) {
      Alert.alert('Erro', errorMessage(e.code));
      setLoading(false);
    }
  };

  return (
    <View style={styles.centered}>
      <Text style={styles.title}>Criar conta</Text>
      <Text style={styles.subtitle}>Escolha seu nome para aparecer no ranking</Text>

      <View style={styles.card}>
        <Input
          placeholder="Nome de jogador"
          autoCapitalize="words"
          value={nome}
          onChangeText={setNome}
        />
        <Input
          placeholder="E-mail"
          keyboardType="email-address"
          value={email}
          onChangeText={setEmail}
        />
        <Input
          placeholder="Senha (mín. 6 caracteres)"
          secureTextEntry
          value={senha}
          onChangeText={setSenha}
        />
        {loading ? (
          <ActivityIndicator color={C.moss} style={{ marginTop: 12 }} />
        ) : (
          <Button title="Cadastrar" onPress={cadastrar} />
        )}
        <Button title="Já tenho conta" variant="ghost" onPress={goLogin} />
      </View>
    </View>
  );
}

// ---------------------------------------------------------------------------
// Tela 3: Ranking
// ---------------------------------------------------------------------------
function RankingScreen({ user }) {
  const [players, setPlayers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let ativo = true;
    const carregar = async () => {
      try {
        const lista = await buscarRanking(user.token);
        if (ativo) setPlayers(lista);
      } catch (e) {
        if (e.status === 401 || e.status === 403) {
          // token expirou (1h) ou regras bloqueando
        }
      } finally {
        if (ativo) setLoading(false);
      }
    };
    carregar();
    const timer = setInterval(carregar, 5000); // atualiza a cada 5s
    return () => {
      ativo = false;
      clearInterval(timer);
    };
  }, []);

  if (loading) return <ActivityIndicator color={C.moss} style={{ marginTop: 40 }} />;

  return (
    <View style={{ flex: 1, padding: 16 }}>
      <Text style={styles.screenTitle}>🏆 Ranking</Text>
      <Text style={styles.hint}>Vitória = 3 pts · Empate = 1 pt · Derrota = 0</Text>
      <FlatList
        data={players}
        keyExtractor={(p) => p.id}
        ListEmptyComponent={<Text style={styles.hint}>Ninguém jogou ainda.</Text>}
        renderItem={({ item, index }) => {
          const me = item.id === user.uid;
          return (
            <View style={[styles.rankRow, me && styles.rankRowMe]}>
              <Text style={styles.rankPos}>{index + 1}º</Text>
              <View style={{ flex: 1 }}>
                <Text style={styles.rankName}>
                  {item.name} {me ? '(você)' : ''}
                </Text>
                <Text style={styles.rankSub}>
                  {item.wins || 0}V · {item.draws || 0}E · {item.losses || 0}D
                </Text>
              </View>
              <Text style={styles.rankPoints}>{item.points || 0}</Text>
            </View>
          );
        }}
      />
    </View>
  );
}

// ---------------------------------------------------------------------------
// Tela 4: Jogo (você = X, computador = O)
// ---------------------------------------------------------------------------
const LINES = [
  [0, 1, 2], [3, 4, 5], [6, 7, 8],
  [0, 3, 6], [1, 4, 7], [2, 5, 8],
  [0, 4, 8], [2, 4, 6],
];

function getWinner(b) {
  for (const [a, c, d] of LINES) {
    if (b[a] && b[a] === b[c] && b[a] === b[d]) return b[a];
  }
  return b.every(Boolean) ? 'draw' : null;
}

function findLineMove(b, mark) {
  for (const line of LINES) {
    const vals = line.map((i) => b[i]);
    if (vals.filter((v) => v === mark).length === 2 && vals.includes(null)) {
      return line[vals.indexOf(null)];
    }
  }
  return null;
}

function cpuMove(b) {
  let m = findLineMove(b, 'O'); // ganhar
  if (m === null) m = findLineMove(b, 'X'); // bloquear
  if (m === null && !b[4]) m = 4; // centro
  if (m === null) {
    const free = b.map((v, i) => (v ? null : i)).filter((v) => v !== null);
    m = free[Math.floor(Math.random() * free.length)];
  }
  return m;
}

function GameScreen({ user }) {
  const [board, setBoard] = useState(Array(9).fill(null));
  const [result, setResult] = useState(null); // null | 'X' | 'O' | 'draw'
  const [thinking, setThinking] = useState(false);
  const [saving, setSaving] = useState(false);

  const registrar = async (res) => {
    const delta =
      res === 'X'
        ? { points: 3, wins: 1 }
        : res === 'draw'
        ? { points: 1, draws: 1 }
        : { points: 0, losses: 1 };
    setSaving(true);
    try {
      await salvarJogador(user, delta);
    } catch (e) {
      Alert.alert('Erro', 'Não foi possível salvar o resultado no ranking.');
    } finally {
      setSaving(false);
    }
  };

  const finalizar = (b) => {
    const w = getWinner(b);
    if (w) {
      setResult(w);
      registrar(w);
      return true;
    }
    return false;
  };

  const jogar = (i) => {
    if (board[i] || result || thinking) return;
    const b = [...board];
    b[i] = 'X';
    setBoard(b);
    if (finalizar(b)) return;

    setThinking(true);
    setTimeout(() => {
      const b2 = [...b];
      b2[cpuMove(b2)] = 'O';
      setBoard(b2);
      setThinking(false);
      finalizar(b2);
    }, 500);
  };

  const reiniciar = () => {
    setBoard(Array(9).fill(null));
    setResult(null);
  };

  const status =
    result === 'X'
      ? '🎉 Você venceu! +3 pts'
      : result === 'O'
      ? '😕 Você perdeu. +0 pts'
      : result === 'draw'
      ? '🤝 Empate! +1 pt'
      : thinking
      ? 'Computador pensando...'
      : 'Sua vez (✕)';

  return (
    <View style={styles.gameWrap}>
      <Text style={styles.screenTitle}>Jogo da Velha</Text>
      <Text style={styles.status}>{status}</Text>

      <View style={styles.board}>
        {board.map((cell, i) => (
          <TouchableOpacity
            key={i}
            style={styles.cell}
            activeOpacity={0.7}
            onPress={() => jogar(i)}>
            <Text style={[styles.cellText, cell === 'O' && { color: C.text }]}>
              {cell === 'X' ? '✕' : cell === 'O' ? '○' : ''}
            </Text>
          </TouchableOpacity>
        ))}
      </View>

      {saving ? (
        <ActivityIndicator color={C.moss} style={{ marginTop: 20 }} />
      ) : (
        result && <Button title="Jogar novamente" onPress={reiniciar} style={{ width: 240 }} />
      )}
    </View>
  );
}

// ---------------------------------------------------------------------------
// App: navegação simples por estado (sem dependências extras)
// ---------------------------------------------------------------------------
export default function App() {
  const [user, setUser] = useState(null);
  const [screen, setScreen] = useState('login'); // login | register | ranking | game

  const onAuth = (u) => {
    setUser(u);
    setScreen('game');
  };
  const sair = () => {
    setUser(null);
    setScreen('login');
  };

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="light-content" backgroundColor={C.bg} />

      {!user && screen === 'login' && <LoginScreen goRegister={() => setScreen('register')} onAuth={onAuth} />}
      {!user && screen === 'register' && <RegisterScreen goLogin={() => setScreen('login')} onAuth={onAuth} />}

      {user && (
        <>
          <View style={styles.header}>
            <Text style={styles.headerUser} numberOfLines={1}>
              {user.displayName || user.email}
            </Text>
            <TouchableOpacity onPress={sair}>
              <Text style={styles.headerLogout}>Sair</Text>
            </TouchableOpacity>
          </View>

          <View style={{ flex: 1 }}>
            {screen === 'ranking' ? <RankingScreen user={user} /> : <GameScreen user={user} />}
          </View>

          <View style={styles.tabBar}>
            {[
              ['game', '🎮 Jogar'],
              ['ranking', '🏆 Ranking'],
            ].map(([key, label]) => (
              <TouchableOpacity key={key} style={styles.tab} onPress={() => setScreen(key)}>
                <Text style={[styles.tabText, screen === key && styles.tabTextActive]}>
                  {label}
                </Text>
              </TouchableOpacity>
            ))}
          </View>
        </>
      )}
    </SafeAreaView>
  );
}

// ---------------------------------------------------------------------------
// Estilos
// ---------------------------------------------------------------------------
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: C.bg,
    paddingTop: Platform.OS === 'android' ? StatusBar.currentHeight : 0,
  },
  centered: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 20 },
  logo: { fontSize: 44, color: C.moss, marginBottom: 6 },
  title: { fontSize: 28, fontWeight: '700', color: C.text },
  subtitle: { fontSize: 14, color: C.muted, marginTop: 4, marginBottom: 24, textAlign: 'center' },
  card: { width: '100%', maxWidth: 380, backgroundColor: C.card, borderRadius: 16, padding: 18 },
  input: {
    backgroundColor: C.cardLight,
    color: C.text,
    borderRadius: 10,
    paddingHorizontal: 14,
    paddingVertical: 12,
    marginBottom: 12,
    fontSize: 15,
  },
  button: { borderRadius: 10, paddingVertical: 13, alignItems: 'center', marginTop: 6 },
  buttonPrimary: { backgroundColor: C.moss },
  buttonGhost: { backgroundColor: 'transparent' },
  buttonText: { color: '#1d1f20', fontWeight: '700', fontSize: 15 },

  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingHorizontal: 16,
    paddingVertical: 12,
    borderBottomWidth: 1,
    borderBottomColor: C.cardLight,
  },
  headerUser: { color: C.text, fontWeight: '600', flex: 1, marginRight: 12 },
  headerLogout: { color: C.moss, fontWeight: '600' },

  tabBar: {
    flexDirection: 'row',
    backgroundColor: C.card,
    borderTopWidth: 1,
    borderTopColor: C.cardLight,
  },
  tab: { flex: 1, alignItems: 'center', paddingVertical: 14 },
  tabText: { color: C.muted, fontWeight: '600' },
  tabTextActive: { color: C.moss },

  screenTitle: { fontSize: 22, fontWeight: '700', color: C.text, textAlign: 'center' },
  hint: { color: C.muted, textAlign: 'center', marginVertical: 10, fontSize: 13 },

  rankRow: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: C.card,
    borderRadius: 12,
    padding: 14,
    marginBottom: 8,
  },
  rankRowMe: { borderWidth: 1.5, borderColor: C.moss },
  rankPos: { color: C.moss, fontWeight: '800', fontSize: 16, width: 40 },
  rankName: { color: C.text, fontWeight: '600', fontSize: 15 },
  rankSub: { color: C.muted, fontSize: 12, marginTop: 2 },
  rankPoints: { color: C.moss, fontWeight: '800', fontSize: 20 },

  gameWrap: { flex: 1, alignItems: 'center', justifyContent: 'center', padding: 16 },
  status: { color: C.muted, fontSize: 16, marginVertical: 16, minHeight: 22 },
  board: {
    width: 288,
    height: 288,
    flexDirection: 'row',
    flexWrap: 'wrap',
    backgroundColor: C.mossDark,
    borderRadius: 12,
    overflow: 'hidden',
  },
  cell: {
    width: 96,
    height: 96,
    borderWidth: 1.5,
    borderColor: C.mossDark,
    backgroundColor: C.card,
    alignItems: 'center',
    justifyContent: 'center',
  },
  cellText: { fontSize: 48, fontWeight: '700', color: C.moss },
});
