<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Messenger with Firebase Auth</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#06b6d4;--muted:#9ca3af;}
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;background:linear-gradient(180deg,#071026 0%, #07172a 100%);color:#e6eef6}
    .app{max-width:900px;margin:28px auto;padding:18px;display:grid;grid-template-columns:1fr 320px;gap:18px}
    .panel{background:rgba(255,255,255,0.03);border-radius:12px;padding:12px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
    h1{font-size:18px;margin:0}
    .room-list{display:flex;gap:8px;flex-wrap:wrap}
    .room{padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.02);cursor:pointer;border:1px solid rgba(255,255,255,0.02)}
    .room.active{background:var(--accent);color:#042022}
    .chat{display:flex;flex-direction:column;height:72vh}
    .messages{flex:1;overflow:auto;padding:12px;display:flex;flex-direction:column;gap:10px}
    .msg{max-width:70%;padding:10px;border-radius:10px;background:rgba(255,255,255,0.03)}
    .msg.me{margin-left:auto;background:linear-gradient(90deg,#06b6d4,#0ea5a3);color:#012;}
    .meta{font-size:12px;color:var(--muted);margin-bottom:6px}
    form{display:flex;gap:8px;padding-top:8px}
    input[type=text]{flex:1;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit}
    button{padding:10px 12px;border-radius:8px;border:none;background:var(--accent);color:#042022;cursor:pointer}
    .small{font-size:13px;color:var(--muted)}
    footer.small{margin-top:10px}
    @media(max-width:880px){.app{grid-template-columns:1fr;padding:12px}.panel{padding:10px}}
  </style>
</head>
<body>
  <div class="app">
    <div class="panel">
      <header>
        <h1>메신저 (Firebase Auth)</h1>
        <div class="small">구글/이메일 로그인 지원</div>
      </header>

      <div id="authSection">
        <button id="googleLogin">Google 로그인</button>
        <div style="margin-top:10px">
          <input id="email" type="email" placeholder="이메일" />
          <input id="password" type="password" placeholder="비밀번호" />
          <button id="emailLogin">이메일 로그인</button>
          <button id="emailSignup">회원가입</button>
        </div>
        <div style="margin-top:10px">
          <button id="logout" style="display:none">로그아웃</button>
        </div>
      </div>

      <div id="userInfo" class="small" style="margin-top:10px"></div>

      <div style="margin-top:10px">
        <label class="small">방 선택</label>
        <div class="room-list" id="rooms"></div>
        <div style="margin-top:8px;display:flex;gap:8px">
          <input id="newRoom" type="text" placeholder="새 방 이름" style="flex:1" />
          <button id="createRoom">생성</button>
        </div>
      </div>
    </div>

    <div class="panel chat">
      <div id="roomTitle">방: <strong>없음</strong></div>
      <div class="messages" id="messages"></div>
      <form id="chatForm">
        <input type="text" id="messageInput" placeholder="메시지 입력..." autocomplete="off" />
        <button type="submit">전송</button>
      </form>
    </div>
  </div>

  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-database-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-auth-compat.js"></script>

  <script>
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_AUTH_DOMAIN",
      databaseURL: "YOUR_DATABASE_URL",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_STORAGE_BUCKET",
      messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();
    const auth = firebase.auth();

    const googleLoginBtn = document.getElementById('googleLogin');
    const emailLoginBtn = document.getElementById('emailLogin');
    const emailSignupBtn = document.getElementById('emailSignup');
    const logoutBtn = document.getElementById('logout');
    const userInfo = document.getElementById('userInfo');
    const roomsEl = document.getElementById('rooms');
    const createRoomBtn = document.getElementById('createRoom');
    const newRoomInput = document.getElementById('newRoom');
    const roomTitle = document.getElementById('roomTitle');
    const messagesEl = document.getElementById('messages');
    const chatForm = document.getElementById('chatForm');
    const messageInput = document.getElementById('messageInput');

    let currentRoom = null;
    let listeners = [];
    const defaultRooms = ['general','random','help'];

    function renderRooms(list){
      roomsEl.innerHTML='';
      list.forEach(r => {
        const btn = document.createElement('div');
        btn.className='room' + (r===currentRoom? ' active':'');
        btn.textContent = r;
        btn.onclick = () => switchRoom(r);
        roomsEl.appendChild(btn);
      });
    }
    renderRooms(defaultRooms);

    createRoomBtn.onclick = ()=>{
      const name = (newRoomInput.value||'').trim();
      if(!name) return alert('방 이름을 입력하세요');
      defaultRooms.push(name);
      renderRooms(defaultRooms);
      newRoomInput.value = '';
      switchRoom(name);
    }

    function switchRoom(room){
      listeners.forEach(off => off()); listeners = [];
      currentRoom = room;
      roomTitle.innerHTML = '방: <strong>' + room + '</strong>';
      renderRooms(defaultRooms);
      messagesEl.innerHTML = '';
      const roomRef = db.ref('rooms/' + room + '/messages');
      const q = roomRef.limitToLast(200);
      const onChild = q.on('child_added', snap => {
        const data = snap.val();
        appendMessage(data);
      });
      listeners.push(()=> q.off('child_added', onChild));
    }

    function appendMessage(data){
      const wrap = document.createElement('div');
      wrap.className = 'msg' + (data.uid === getMyId() ? ' me' : '');
      const meta = document.createElement('div'); meta.className='meta';
      meta.textContent = (data.nick||'익명') + ' · ' + new Date(data.ts).toLocaleTimeString();
      const body = document.createElement('div'); body.textContent = data.text;
      wrap.appendChild(meta); wrap.appendChild(body);
      messagesEl.appendChild(wrap);
      messagesEl.scrollTop = messagesEl.scrollHeight;
    }

    function getMyId(){
      return auth.currentUser ? auth.currentUser.uid : null;
    }

    chatForm.addEventListener('submit', e=>{
      e.preventDefault();
      const text = (messageInput.value||'').trim();
      if(!text) return;
      if(!currentRoom) return alert('방을 선택하세요');
      if(!auth.currentUser) return alert('로그인 후 이용하세요');

      const msg = {
        text: text,
        nick: auth.currentUser.displayName || auth.currentUser.email || '익명',
        ts: Date.now(),
        uid: getMyId()
      };

      const roomRef = db.ref('rooms/' + currentRoom + '/messages');
      roomRef.push(msg).then(()=>{
        messageInput.value = '';
      }).catch(err=>{
        console.error(err); alert('전송 실패');
      });
    });

    // Auth event
    auth.onAuthStateChanged(user => {
      if(user){
        userInfo.textContent = `로그인: ${user.displayName || user.email}`;
        logoutBtn.style.display = 'inline-block';
      } else {
        userInfo.textContent = '로그인 필요';
        logoutBtn.style.display = 'none';
      }
    });

    googleLoginBtn.onclick = () => {
      const provider = new firebase.auth.GoogleAuthProvider();
      auth.signInWithPopup(provider).catch(console.error);
    };

    emailLoginBtn.onclick = () => {
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      auth.signInWithEmailAndPassword(email, password).catch(console.error);
    };

    emailSignupBtn.onclick = () => {
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      auth.createUserWithEmailAndPassword(email, password).catch(console.error);
    };

    logoutBtn.onclick = () => {
      auth.signOut();
    };

    switchRoom('general');
  </script>
</body>
</html>
