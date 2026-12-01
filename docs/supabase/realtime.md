---
icon: lucide/waves
description: Supabase Realtime configuration — which tables are published and used for live updates.
---

# Realtime

## Publication Configuration

The `supabase_realtime` publication includes the following tables for real-time subscriptions:

```sql
ALTER PUBLICATION supabase_realtime ADD TABLE bookings;
ALTER PUBLICATION supabase_realtime ADD TABLE booking_status_history;
ALTER PUBLICATION supabase_realtime ADD TABLE notifications;
ALTER PUBLICATION supabase_realtime ADD TABLE messages;
ALTER PUBLICATION supabase_realtime ADD TABLE chats;
ALTER PUBLICATION supabase_realtime ADD TABLE offers;
ALTER PUBLICATION supabase_realtime ADD TABLE promotions;
```

## Usage in Apps

### Flutter (Mobile)

```dart
// Bookings real-time stream
supabase
  .from('bookings')
  .stream(primaryKey: ['id'])
  .eq('user_id', userId)
  .booking('created_at', ascending: false);

// Chat rooms stream
supabase
  .from('chats')
  .stream(primaryKey: ['id'])
  .in('id', myChatIds);

// Messages stream
supabase
  .from('messages')
  .stream(primaryKey: ['id'])
  .eq('chat_id', chatId);
```

### React (Web)

```javascript
// Notification subscription
const subscription = supabase
  .channel('notifications')
  .on('postgres_changes',
    { event: 'INSERT', schema: 'public', table: 'notifications',
      filter: `user_id=eq.${userId}` },
    (payload) => {
      // Show toast or badge update
      dispatch(addNotification(payload.new));
    }
  )
  .subscribe();

// Booking changes subscription
supabase
  .channel('bookings')
  .on('postgres_changes',
    { event: '*', schema: 'public', table: 'bookings' },
    () => { dispatch(fetchBookings()); }
  )
  .subscribe();
```

## Broadcast Channels

| Channel | Table | Events | Purpose |
|---------|-------|--------|---------|
| `bookings-channel` | bookings | `*` | Real-time booking list updates |
| `notifications` | notifications | INSERT | New notification alerts |
| `chat-{chatId}` | messages | INSERT | Live chat messages |
| N/A | chats | UPDATE | Last message preview update |

## Related

- [RLS Policies](./rls-policies.md) — Policies governing real-time access
