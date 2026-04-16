const STORAGE_KEY = "cyberpunk_board_posts_v1";

const postForm = document.getElementById("postForm");
const nameInput = document.getElementById("nameInput");
const emailInput = document.getElementById("emailInput");
const contentInput = document.getElementById("contentInput");
const postList = document.getElementById("postList");
const clearFormBtn = document.getElementById("clearFormBtn");

function loadPosts() {
  const raw = localStorage.getItem(STORAGE_KEY);
  if (!raw) return [];
  try {
    return JSON.parse(raw);
  } catch {
    return [];
  }
}

function savePosts(posts) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(posts));
}

function formatDate(dateString) {
  const d = new Date(dateString);
  if (Number.isNaN(d.getTime())) return "날짜 정보 없음";
  return d.toLocaleString("ko-KR");
}

function escapeHtml(str) {
  return str
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#39;");
}

function createId() {
  return Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
}

function renderPosts() {
  const posts = loadPosts();

  if (posts.length === 0) {
    postList.innerHTML = `<div class="empty-message">아직 등록된 글이 없습니다.</div>`;
    return;
  }

  postList.innerHTML = posts
    .slice()
    .reverse()
    .map((post) => {
      const repliesHtml = (post.replies || [])
        .map(
          (reply) => `
            <div class="reply-card">
              <div class="reply-head">
                <div>
                  <div class="reply-author">${escapeHtml(reply.name)}</div>
                  <div class="reply-email">${escapeHtml(reply.email)}</div>
                </div>
                <div class="reply-date">${formatDate(reply.createdAt)}</div>
              </div>
              <div class="reply-content">${escapeHtml(reply.content)}</div>
              <div class="reply-actions">
                <button class="action-btn" onclick="toggleReplyEdit('${post.id}', '${reply.id}')">수정</button>
                <button class="delete-btn" onclick="deleteReply('${post.id}', '${reply.id}')">삭제</button>
              </div>
              <div class="edit-box" id="reply-edit-${reply.id}" style="display:none;">
                <textarea id="reply-edit-text-${reply.id}">${escapeHtml(reply.content)}</textarea>
                <div class="post-actions">
                  <button class="save-btn" onclick="saveReplyEdit('${post.id}', '${reply.id}')">저장</button>
                  <button class="cancel-btn" onclick="toggleReplyEdit('${post.id}', '${reply.id}')">취소</button>
                </div>
              </div>
            </div>
          `
        )
        .join("");

      return `
        <div class="post-card">
          <div class="post-head">
            <div>
              <div class="post-author">${escapeHtml(post.name)}</div>
              <div class="post-email">${escapeHtml(post.email)}</div>
            </div>
            <div class="post-date">${formatDate(post.createdAt)}</div>
          </div>

          <div class="post-content">${escapeHtml(post.content)}</div>

          <div class="post-actions">
            <button class="action-btn" onclick="toggleEdit('${post.id}')">수정</button>
            <button class="reply-btn" onclick="toggleReply('${post.id}')">답글</button>
            <button class="delete-btn" onclick="deletePost('${post.id}')">삭제</button>
          </div>

          <div class="edit-box" id="edit-${post.id}" style="display:none;">
            <textarea id="edit-text-${post.id}">${escapeHtml(post.content)}</textarea>
            <div class="post-actions">
              <button class="save-btn" onclick="saveEdit('${post.id}')">저장</button>
              <button class="cancel-btn" onclick="toggleEdit('${post.id}')">취소</button>
            </div>
          </div>

          <div class="reply-box" id="reply-${post.id}" style="display:none;">
            <input type="text" id="reply-name-${post.id}" placeholder="이름" maxlength="30" />
            <input type="email" id="reply-email-${post.id}" placeholder="이메일" maxlength="60" />
            <textarea id="reply-text-${post.id}" placeholder="답글 내용을 입력하세요." maxlength="300"></textarea>
            <div class="post-actions">
              <button class="save-btn" onclick="saveReply('${post.id}')">등록</button>
              <button class="cancel-btn" onclick="toggleReply('${post.id}')">취소</button>
            </div>
          </div>

          ${
            repliesHtml
              ? `<div class="reply-list">${repliesHtml}</div>`
              : ""
          }
        </div>
      `;
    })
    .join("");
}

postForm.addEventListener("submit", (e) => {
  e.preventDefault();

  const name = nameInput.value.trim();
  const email = emailInput.value.trim();
  const content = contentInput.value.trim();

  if (!name || !email || !content) {
    alert("이름, 이메일, 내용을 모두 입력하세요.");
    return;
  }

  const posts = loadPosts();
  posts.push({
    id: createId(),
    name,
    email,
    content,
    createdAt: new Date().toISOString(),
    replies: []
  });

  savePosts(posts);
  postForm.reset();
  renderPosts();
});

clearFormBtn.addEventListener("click", () => {
  postForm.reset();
});

function toggleEdit(postId) {
  const box = document.getElementById(`edit-${postId}`);
  if (!box) return;
  box.style.display = box.style.display === "none" ? "block" : "none";
}

function saveEdit(postId) {
  const textArea = document.getElementById(`edit-text-${postId}`);
  if (!textArea) return;

  const value = textArea.value.trim();
  if (!value) {
    alert("내용을 입력하세요.");
    return;
  }

  const posts = loadPosts();
  const target = posts.find((post) => post.id === postId);
  if (!target) return;

  target.content = value;
  savePosts(posts);
  renderPosts();
}

function deletePost(postId) {
  if (!confirm("이 글을 삭제할까요?")) return;

  const posts = loadPosts().filter((post) => post.id !== postId);
  savePosts(posts);
  renderPosts();
}

function toggleReply(postId) {
  const box = document.getElementById(`reply-${postId}`);
  if (!box) return;
  box.style.display = box.style.display === "none" ? "block" : "none";
}

function saveReply(postId) {
  const nameEl = document.getElementById(`reply-name-${postId}`);
  const emailEl = document.getElementById(`reply-email-${postId}`);
  const textEl = document.getElementById(`reply-text-${postId}`);

  if (!nameEl || !emailEl || !textEl) return;

  const name = nameEl.value.trim();
  const email = emailEl.value.trim();
  const content = textEl.value.trim();

  if (!name || !email || !content) {
    alert("답글의 이름, 이메일, 내용을 모두 입력하세요.");
    return;
  }

  const posts = loadPosts();
  const target = posts.find((post) => post.id === postId);
  if (!target) return;

  target.replies.push({
    id: createId(),
    name,
    email,
    content,
    createdAt: new Date().toISOString()
  });

  savePosts(posts);
  renderPosts();
}

function deleteReply(postId, replyId) {
  if (!confirm("이 답글을 삭제할까요?")) return;

  const posts = loadPosts();
  const target = posts.find((post) => post.id === postId);
  if (!target) return;

  target.replies = target.replies.filter((reply) => reply.id !== replyId);
  savePosts(posts);
  renderPosts();
}

function toggleReplyEdit(postId, replyId) {
  const box = document.getElementById(`reply-edit-${replyId}`);
  if (!box) return;
  box.style.display = box.style.display === "none" ? "block" : "none";
}

function saveReplyEdit(postId, replyId) {
  const textArea = document.getElementById(`reply-edit-text-${replyId}`);
  if (!textArea) return;

  const value = textArea.value.trim();
  if (!value) {
    alert("내용을 입력하세요.");
    return;
  }

  const posts = loadPosts();
  const post = posts.find((item) => item.id === postId);
  if (!post) return;

  const reply = post.replies.find((item) => item.id === replyId);
  if (!reply) return;

  reply.content = value;
  savePosts(posts);
  renderPosts();
}

window.toggleEdit = toggleEdit;
window.saveEdit = saveEdit;
window.deletePost = deletePost;
window.toggleReply = toggleReply;
window.saveReply = saveReply;
window.deleteReply = deleteReply;
window.toggleReplyEdit = toggleReplyEdit;
window.saveReplyEdit = saveReplyEdit;

renderPosts();