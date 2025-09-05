# 🧨 Reza's Guest Battle Script

Welcome to the legendary Linux duel between Ali and Reza!  
Ali, once again defeated, returns with a cunning challenge to test Reza’s command-line prowess.  
This repo contains a scenario that demands precision, creativity, and mastery of Linux user management—without relying on `usermod` or pipelines.

---

## 🎯 Objective

Reza must complete the following tasks using only valid Linux commands:

1. **Create a group** named `reza-guests`.
2. **Create two users**: `user1` and `user2`, each with:
   - Their own home directory.
   - No password.
   - Membership in the shared group `reza-guests`.
3. **Clean up** by removing:
   - Both users.
   - Their home directories.
   - The `reza-guests` group.

---

## 🧠 Constraints

- ❌ Do **not** use `usermod`.
- ❌ Do **not** use pipelines.
- ✅ Use `useradd` with the `-G` option to assign group membership.
- ✅ Ensure home directories are created and deleted properly.
- ✅ No need for comments or password setup.

---

## 🛡️ Victory Conditions

Reza completes all tasks with clean, efficient commands.  
Ali is left speechless.  
The terminal is silent.  
The honor is restored.

---

## 📁 Files

This repo may include:

- `challenge.sh` – A script to automate the scenario.
- `README.md` – You’re reading it.
- `cleanup.sh` – Optional script to remove all traces.

---

## 💬 Final Words

This is more than a script.  
It’s a tale of redemption, precision, and shell-fu.  
May your `useradd` be swift and your `rm -r` merciless.

```bash
# Let the battle begin.
```

