# Security
For request DTOs, use `new ValidationPipe({ transform: true })` for the controller, `@Exclude()` for the DTO class and `@Expose()` for the class properties.

```typescript
@Exclude()
export class CreateUserDto {
  @Expose()
  username!: string;
  @Expose()
  password!: string;
}

// UserController
@Post()
@UsePipes(new ValidationPipe({ transform: true }))
async create(@Body() createUserDto: CreateUserDto): Promise<UserDto> {
  const user = await this.userService.create(createUserDto);
  return user.dto;
}
```

This way we assure no extra properties are inserted in the DTO.

```typescript
{
  "username": "oi",
  "password": "oi",
  // role will be excluded after transformation
  "role": "admin"
}
```

# Static Files
Import the following module in `AppModule`

```typescript
ServeStaticModule.forRoot({
  rootPath: join(__dirname, 'public'),
  exclude: ['/api/*'],
}),
```

# Prefix modules with `/api/`

```typescript

RouterModule.register([
  {
    path: 'api',
    module: AppModule,
    children: [
      {
        path: '/',
        module: UserModule,
      },
      {
        path: '/',
        module: AuthModule,
      },
    ],
  },
]),
```