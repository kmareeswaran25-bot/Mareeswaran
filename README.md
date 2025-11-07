# Mareeswaran
# Frontend-project
import React, { useEffect, useState } from "react";

const STORAGE_KEY = "demo-blog-data-v1";

function uid(prefix = "id") {
  return prefix + "_" + Math.random().toString(36).slice(2, 9);
}

const samplePosts = [
  {
    id: uid("post"),
    title: "Welcome to the Demo Blog",
    slug: "welcome-to-demo-blog",
    content:
      "This is a sample post. Use this demo to add posts, view them, and leave comments. Comments are saved locally in your browser.",
    createdAt: new Date().toISOString(),
    comments: [
      {
        id: uid("c"),
        author: "Alice",
        text: "Nice demo!",
        createdAt: new Date().toISOString(),
      },
    ],
  },
  {
    id: uid("post"),
    title: "Second Post — How to use",
    slug: "second-post-how-to-use",
    content:
      "Click a post to read it, then scroll to the comment box to add your thoughts. You can also create new posts using the form.",
    createdAt: new Date().toISOString(),
    comments: [],
  },
];

export default function BlogApp() {
  const [data, setData] = useState(() => {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) return JSON.parse(raw);
    } catch (e) {
      console.error("Failed reading storage", e);
    }
    return { posts: samplePosts };
  });

  const [selectedPostId, setSelectedPostId] = useState(
    data.posts?.[0]?.id ?? null
  );

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    } catch (e) {
      console.error("Failed saving storage", e);
    }
  }, [data]);

  function addPost(title, content) {
    const newPost = {
      id: uid("post"),
      title: title || "Untitled",
      slug: (title || "untitled").toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/(^-|-$)/g, ""),
      content: content || "",
      createdAt: new Date().toISOString(),
      comments: [],
    };
    setData((d) => ({ posts: [newPost, ...d.posts] }));
    setSelectedPostId(newPost.id);
  }

  function addComment(postId, author, text) {
    if (!text || !postId) return;
    setData((d) => {
      const posts = d.posts.map((p) =>
        p.id === postId
          ? {
              ...p,
              comments: [
                ...p.comments,
                { id: uid("c"), author: author || "Anonymous", text, createdAt: new Date().toISOString() },
              ],
            }
          : p
      );
      return { posts };
    });
  }

  function deleteComment(postId, commentId) {
    setData((d) => ({
      posts: d.posts.map((p) =>
        p.id === postId ? { ...p, comments: p.comments.filter((c) => c.id !== commentId) } : p
      ),
    }));
  }

  function editComment(postId, commentId, newText) {
    setData((d) => ({
      posts: d.posts.map((p) =>
        p.id === postId
          ? { ...p, comments: p.comments.map((c) => (c.id === commentId ? { ...c, text: newText } : c)) }
          : p
      ),
    }));
  }

  function deletePost(postId) {
    const remaining = data.posts.filter((p) => p.id !== postId);
    setData({ posts: remaining });
    if (selectedPostId === postId) setSelectedPostId(remaining?.[0]?.id ?? null);
  }

  function updatePost(postId, fields) {
    setData((d) => ({
      posts: d.posts.map((p) => (p.id === postId ? { ...p, ...fields } : p)),
    }));
  }

  const posts = data.posts || [];
  const selectedPost = posts.find((p) => p.id === selectedPostId) || posts[0] || null;

  return (
    <div className="min-h-screen p-6 bg-slate-50 font-sans">
      <div className="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-6">
        <aside className="md:col-span-1 bg-white rounded-2xl shadow p-4">
          <h2 className="text-2xl font-semibold mb-3">Demo Blog</h2>
          <NewPostForm onCreate={addPost} />
          <div className="mt-4">
            <h3 className="font-medium mb-2">Posts</h3>
            <div className="space-y-2">
              {posts.map((post) => (
                <div
                  key={post.id}
                  className={`p-3 rounded-lg cursor-pointer border ${post.id === selectedPostId ? "border-blue-300 bg-blue-50" : "border-transparent hover:border-slate-200"}`}
                  onClick={() => setSelectedPostId(post.id)}
                >
                  <div className="flex justify-between items-start">
                    <div>
                      <div className="font-semibold text-sm">{post.title}</div>
                      <div className="text-xs text-slate-500">{new Date(post.createdAt).toLocaleString()}</div>
                    </div>
                    <div className="text-xs text-slate-400">{post.comments.length} 💬</div>
                  </div>
                </div>
              ))}
              {posts.length === 0 && <div className="text-sm text-slate-500">No posts yet — create one above.</div>}
            </div>
          </div>
        </aside>

        <main className="md:col-span-2 bg-white rounded-2xl shadow p-6">
          {selectedPost ? (
            <PostView
              post={selectedPost}
              onAddComment={addComment}
              onDeleteComment={deleteComment}
              onEditComment={editComment}
              onDeletePost={deletePost}
              onUpdatePost={updatePost}
            />
          ) : (
            <div className="text-center py-20 text-slate-500">Select a post or create a new one to get started.</div>
          )}
        </main>
      </div>
    </div>
  );
}

function NewPostForm({ onCreate }) {
  const [title, setTitle] = useState("");
  const [content, setContent] = useState("");

  function submit(e) {
    e.preventDefault();
    if (!title.trim() && !content.trim()) return;
    onCreate(title.trim(), content.trim());
    setTitle("");
    setContent("");
  }

  return (
    <form onSubmit={submit} className="space-y-2">
      <input
        className="w-full p-2 rounded-md border placeholder:text-slate-400"
        placeholder="Post title"
        value={title}
        onChange={(e) => setTitle(e.target.value)}
      />
      <textarea
        className="w-full p-2 rounded-md border placeholder:text-slate-400"
        rows={3}
        placeholder="Short content / excerpt"
        value={content}
        onChange={(e) => setContent(e.target.value)}
      />
      <div className="flex gap-2">
        <button type="submit" className="px-3 py-2 rounded-lg bg-slate-800 text-white text-sm">Create post</button>
      </div>
    </form>
  );
}

function PostView({ post, onAddComment, onDeleteComment, onEditComment, onDeletePost, onUpdatePost }) {
  const [editing, setEditing] = useState(false);
  const [title, setTitle] = useState(post.title);
  const [content, setContent] = useState(post.content);

  useEffect(() => {
    setTitle(post.title);
    setContent(post.content);
  }, [post.id]);

  function saveEdits() {
    onUpdatePost(post.id, { title: title.trim() || "Untitled", content: content });
    setEditing(false);
  }

  return (
    <div>
      <div className="flex justify-between items-start gap-4">
        <div>
          {editing ? (
            <input className="text-2xl font-bold w-full p-1 border-b" value={title} onChange={(e) => setTitle(e.target.value)} />
          ) : (
            <h1 className="text-2xl font-bold">{post.title}</h1>
          )}
          <div className="text-xs text-slate-500">{new Date(post.createdAt).toLocaleString()}</div>
        </div>
        <div className="flex gap-2">
          {editing ? (
            <>
              <button className="px-3 py-1 rounded bg-green-600 text-white text-sm" onClick={saveEdits}>Save</button>
              <button className="px-3 py-1 rounded bg-slate-200 text-sm" onClick={() => { setEditing(false); setTitle(post.title); setContent(post.content); }}>Cancel</button>
            </>
          ) : (
            <>
              <button className="px-3 py-1 rounded bg-blue-600 text-white text-sm" onClick={() => setEditing(true)}>Edit</button>
              <button className="px-3 py-1 rounded bg-rose-600 text-white text-sm" onClick={() => onDeletePost(post.id)}>Delete</button>
            </>
          )}
        </div>
      </div>

      <div className="mt-4 prose max-w-full whitespace-pre-wrap text-slate-800">{editing ? (
        <textarea className="w-full p-2 border rounded" rows={6} value={content} onChange={(e) => setContent(e.target.value)} />
      ) : (
        <div>{post.content}</div>
      )}</div>

      <hr className="my-6" />

      <CommentsSection
        postId={post.id}
        comments={post.comments}
        onAdd={(author, text) => onAddComment(post.id, author, text)}
        onDelete={(cid) => onDeleteComment(post.id, cid)}
        onEdit={(cid, newText) => onEditComment(post.id, cid, newText)}
      />
    </div>
  );
}

function CommentsSection({ postId, comments = [], onAdd, onDelete, onEdit }) {
  const [author, setAuthor] = useState("");
  const [text, setText] = useState("");

  function submit(e) {
    e.preventDefault();
    if (!text.trim()) return;
    onAdd(author.trim() || "Anonymous", text.trim());
    setText("");
  }

  return (
    <div>
      <h3 className="font-semibold">Comments ({comments.length})</h3>
      <form onSubmit={submit} className="mt-3 grid grid-cols-1 md:grid-cols-3 gap-2 items-start">
        <input placeholder="Your name (optional)" value={author} onChange={(e) => setAuthor(e.target.value)} className="p-2 rounded border md:col-span-1" />
        <textarea placeholder="Add a comment..." value={text} onChange={(e) => setText(e.target.value)} rows={2} className="p-2 rounded border md:col-span-2" />
        <div className="md:col-span-3 text-right">
          <button type="submit" className="mt-2 px-3 py-2 rounded bg-slate-800 text-white">Post comment</button>
        </div>
      </form>

      <div className="mt-4 space-y-3">
        {comments.map((c) => (
          <CommentCard key={c.id} comment={c} onDelete={() => onDelete(c.id)} onEdit={(newText) => onEdit(c.id, newText)} />
        ))}
        {comments.length === 0 && <div className="text-sm text-slate-500">No comments yet. Be the first to comment!</div>}
      </div>
    </div>
  );
}

function CommentCard({ comment, onDelete, onEdit }) {
  const [editing, setEditing] = useState(false);
  const [text, setText] = useState(comment.text);

  function save() {
    if (!text.trim()) return;
    onEdit(text.trim());
    setEditing(false);
  }

  return (
    <div className="border rounded p-3 bg-white shadow-sm">
      <div className="flex justify-between items-start gap-4">
        <div>
          <div className="font-medium">{comment.author}</div>
          <div className="text-xs text-slate-500">{new Date(comment.createdAt).toLocaleString()}</div>
        </div>
        <div className="text-sm text-slate-400 flex gap-2">
          {editing ? (
            <>
              <button onClick={save} className="px-2 py-1 rounded bg-green-600 text-white text-xs">Save</button>
              <button onClick={() => { setEditing(false); setText(comment.text); }} className="px-2 py-1 rounded bg-slate-200 text-xs">Cancel</button>
            </>
          ) : (
            <>
              <button onClick={() => setEditing(true)} className="px-2 py-1 rounded bg-slate-100 text-xs">Edit</button>
              <button onClick={onDelete} className="px-2 py-1 rounded bg-rose-100 text-xs">Delete</button>
            </>
          )}
        </div>
      </div>
      <div className="mt-2">
        {editing ? (
          <textarea className="w-full p-2 border rounded" rows={3} value={text} onChange={(e) => setText(e.target.value)} />
        ) : (
          <div className="whitespace-pre-wrap">{comment.text}</div>
        )}
      </div>
    </div>
  );
}
