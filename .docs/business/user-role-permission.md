## Chỉ có admin mới có quyền thêm sửa xoá, còn những role khác chỉ cho phép xem. Lấy role như sau:

Không tạo schema mới ở DB, dùng hoàn toàn get user của clerk

```tsx
import { auth, currentUser } from "@clerk/nextjs/server";

const { sessionClaims } = await auth();
const user = await currentUser();
const role =
  (sessionClaims?.metadata as { role?: string })?.role ??
  (user?.publicMetadata?.role as string) ??
  UserRole.USER;
console.log("role", role);
const canEdit = role.toLowerCase() === UserRole.ADMIN.toLowerCase();
```
