export default {
  async fetch(request, env) {
    const stmt = env.DB.prepare('SELECT * FROM comments LIMIT 3');