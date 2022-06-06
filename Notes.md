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

# Test if decorator is being applied
Ex: `@UsePipes(ParsingPipe)`
```typescript
jest.mock('@nestjs/common', () => {
  const actual = jest.requireActual('@nestjs/common');
  return {
    ...actual,
    UsePipes: jest.fn((...args0: unknown[]) => {
      return jest.fn((...args1: unknown[]) => {
        actual.UsePipes(...args0)(...args1);
      });
    }),
  };
});

const UsePipesMock = jest.mocked(UsePipes);

it('should be decorated with UsePipes that uses ParsingPipe', () => {
  const isDecoratingCreateFunction = (
    decorator: jest.MockResult<ClassDecorator & MethodDecorator>
  ) => {
    return decorator.value.mock.calls[0][2].value === controller.create;
  };

  const callIndex = UsePipesMock.mock.results.findIndex(isDecoratingCreateFunction);

  expect(callIndex).toBeGreaterThanOrEqual(0);

  const argument = UsePipesMock.mock.calls[callIndex][0];

  expect(argument).toBe(ParsingPipe);
});

```

# Integration Test
```typescript

describe('UserController', () => {
  let app: INestApplication;

  beforeEach(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [UserModule, DatabaseValidationModule],
      // controllers: [UserController],
    })
      .useMocker(createMock)
      .compile();

    app = moduleFixture.createNestApplication();

    useContainer(app.select(UserModule), { fallbackOnErrors: true });

    await app.init();
  });

  it('should return validation errors', () => {
    return request(app.getHttpServer()).post('/users').expect(400).expect(expectedPayload);
  });
});
```