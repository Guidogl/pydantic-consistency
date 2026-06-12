# Pydantic patterns — deep reference

Target: Pydantic v2 (2.x). Read this when a SKILL.md rule needs justification, when
migrating v1 code, or when debugging a validator that "used to work."

## 1. Migration map: v1 → v2

| v1 (do not write) | v2 replacement | Status in v2 |
| --- | --- | --- |
| `@validator("f", pre=True)` | `@field_validator("f", mode="before")` | deprecated alias |
| `@validator("f", each_item=True)` | validate the container, or `Annotated` item type | `each_item` gone |
| `@root_validator(pre=True)` | `@model_validator(mode="before")` | deprecated alias |
| `@root_validator()` | `@model_validator(mode="after")` (receives `self`) | deprecated alias |
| `model.dict()` | `model.model_dump()` | deprecated |
| `model.json()` | `model.model_dump_json()` | deprecated |
| `Model.parse_obj(d)` | `Model.model_validate(d)` | deprecated |
| `Model.parse_raw(s)` | `Model.model_validate_json(s)` | deprecated |
| `Model.construct(...)` | `Model.model_construct(...)` | deprecated |
| `model.copy(update=...)` | `model.model_copy(update=...)` | deprecated |
| `Model.schema()` / `schema_json()` | `Model.model_json_schema()` | deprecated |
| `Model.update_forward_refs()` | `Model.model_rebuild()` | deprecated |
| `model.__fields__` | `Model.model_fields` | deprecated access |
| `model.__fields_set__` | `model.model_fields_set` | renamed |
| `class Config:` | `model_config = ConfigDict(...)` | deprecated |
| `Config.allow_population_by_field_name` | `ConfigDict(populate_by_name=True)` | renamed |
| `Config.orm_mode = True` | `ConfigDict(from_attributes=True)` | renamed |
| `Config.allow_mutation = False` | `ConfigDict(frozen=True)` | renamed |
| `Config.json_encoders` | `@field_serializer` / `@model_serializer` | deprecated |
| `Config.min_anystr_length` | `ConfigDict(str_min_length=...)` | renamed |
| `Config.anystr_lower` | `ConfigDict(str_to_lower=True)` | renamed |
| `from pydantic import BaseSettings` | `from pydantic_settings import BaseSettings` | moved out |
| `class Wrapper(BaseModel): __root__: list[int]` | `RootModel[list[int]]` or `TypeAdapter(list[int])` | `__root__` removed |
| `pydantic.validate_arguments` | `pydantic.validate_call` | renamed |
| `Field(..., const=True)` | `Literal["value"]` | `const` removed |
| `Field(..., regex=...)` | `Field(pattern=...)` | renamed |
| `Field(..., min_items=, max_items=)` | `Field(min_length=, max_length=)` | renamed |
| `conlist(int, min_items=1)` | `Annotated[list[int], Field(min_length=1)]` | prefer Annotated |
| `pydantic.error_wrappers.ValidationError` | `pydantic.ValidationError` | moved |
| `GenericModel` | plain `BaseModel` with `Generic[T]` | `GenericModel` removed |

## 2. Validators

### field_validator

```python
from pydantic import BaseModel, ValidationInfo, field_validator

class Order(BaseModel):
    sku: str
    qty: int
    unit_price: float

    @field_validator("sku", mode="before")
    @classmethod
    def strip_sku(cls, v: object) -> object:
        return v.strip().upper() if isinstance(v, str) else v

    @field_validator("qty")
    @classmethod
    def qty_positive(cls, v: int, info: ValidationInfo) -> int:
        if v <= 0:
            raise ValueError(f"{info.field_name} must be positive")
        return v
```

- `mode="before"` runs on raw input (any type) before coercion; `mode="after"` runs on
  the already-validated, correctly-typed value. Default is `"after"`.
- The decorator must come **above** `@classmethod`; v2 raises a clear error if you forget,
  but generated code often drops `@classmethod` entirely — keep it.
- Cross-field access inside a field validator: `info.data` contains *previously validated*
  fields only (definition order matters). For real multi-field rules, use a model validator.
- `@field_validator("*")` applies to every field; pass multiple names for a subset.

### model_validator

```python
from typing import Self
from pydantic import BaseModel, model_validator

class Range(BaseModel):
    lo: int
    hi: int

    @model_validator(mode="before")
    @classmethod
    def accept_tuple(cls, data: object) -> object:
        if isinstance(data, (tuple, list)) and len(data) == 2:
            return {"lo": data[0], "hi": data[1]}
        return data

    @model_validator(mode="after")
    def check_order(self) -> Self:
        if self.lo > self.hi:
            raise ValueError("lo must not exceed hi")
        return self
```

- `mode="after"` receives and must return `self` (an instance method) — this is the
  biggest signature change from `@root_validator`, which received a `values` dict.
- `mode="before"` receives the raw input (often a dict, but not guaranteed) and is a
  classmethod.
- Mutating `self` in an after-validator on a `frozen=True` model raises — compute derived
  values with `@computed_field` instead.

## 3. Fields, defaults, optionality

```python
from typing import Annotated
from pydantic import BaseModel, Field

PortNumber = Annotated[int, Field(ge=1, le=65535)]

class Server(BaseModel):
    host: str                                   # required
    port: PortNumber = 8080                     # constrained, with default
    alias_name: str = Field(alias="aliasName")  # input key differs
    note: str | None = None                     # optional AND defaulted
    labels: dict[str, str] = Field(default_factory=dict)
```

- **Required vs nullable are independent axes in v2.** `x: int | None` = required, may be
  null. `x: int | None = None` = optional. `x: int = 5` = optional, non-null. v1 conflated
  these; v2 code ported mechanically breaks here.
- `default_factory` for every mutable default (`list`, `dict`, `set`, model instances).
  Pydantic deep-copies plain mutable defaults so sharing bugs don't occur, but
  `default_factory` is the explicit, lint-clean house style.
- `Annotated` aliases (`PortNumber` above) are the reuse mechanism — define once, use in
  many models, also works with `TypeAdapter`.
- Aliases: `populate_by_name=True` in `model_config` lets callers use either the field
  name or alias; `model_dump(by_alias=True)` to emit aliases. v2.x also offers
  `alias_generator=to_camel` (from `pydantic.alias_generators`) for whole-model camelCase.

## 4. Serialization

```python
from datetime import datetime
from pydantic import BaseModel, field_serializer

class Event(BaseModel):
    name: str
    at: datetime

    @field_serializer("at")
    def serialize_at(self, v: datetime) -> str:
        return v.isoformat(timespec="seconds")

e = Event(name="deploy", at=datetime(2026, 6, 10, 12, 0))
e.model_dump()              # {'name': 'deploy', 'at': '2026-06-10T12:00:00'}
e.model_dump_json()         # '{"name":"deploy","at":"2026-06-10T12:00:00"}'
```

- `model_dump()` default is `mode="python"`: non-JSON types pass through as objects.
  `mode="json"` produces only JSON-compatible primitives. Choose per destination.
- Useful kwargs (same names on `model_dump_json`): `exclude_none=True`,
  `exclude_unset=True` (only explicitly-provided fields — the PATCH idiom),
  `exclude_defaults=True`, `include=`/`exclude=`, `by_alias=True`.
- `@computed_field` + `@property` adds derived read-only fields that appear in dumps and
  the JSON schema:

  ```python
  from pydantic import BaseModel, computed_field

  class Rect(BaseModel):
      w: float
      h: float

      @computed_field
      @property
      def area(self) -> float:
          return self.w * self.h
  ```

- `@model_serializer` replaces whole-model serialization when the output shape differs
  from the field structure — rare; prefer `field_serializer`.

## 5. TypeAdapter, RootModel, dataclasses

```python
from pydantic import TypeAdapter

ItemsAdapter = TypeAdapter(list[dict[str, int]])   # build ONCE at module level
items = ItemsAdapter.validate_python(raw)
payload = ItemsAdapter.dump_json(items)
```

- `TypeAdapter` validates/serializes any type — lists, unions, `TypedDict`, dataclasses —
  without a wrapper model. Construct it once and reuse; building per call repeats schema
  compilation.
- `RootModel[list[Item]]` when you need a *model* whose JSON form is the bare list
  (the v2 replacement for `__root__`).
- `@pydantic.dataclasses.dataclass` gives validated stdlib-compatible dataclasses; plain
  `dataclasses.dataclass` + `TypeAdapter` at the boundary is the lighter option for
  internal types. Don't make everything a `BaseModel` by reflex.

## 6. Strict vs lax, and ConfigDict

- Default ("lax") coercion: `"3"` → `int 3`, `"true"` → `bool True`, int → float. Usually
  right for query params and env vars; wrong when distinguishing types matters.
- Strictness knobs, narrowest first: `Annotated[int, Field(strict=True)]` per field;
  `ConfigDict(strict=True)` per model; `Model.model_validate(data, strict=True)` per call.
- Common `ConfigDict` keys: `extra="forbid"|"ignore"|"allow"`, `frozen=True`,
  `from_attributes=True` (ORM objects), `populate_by_name=True`, `str_strip_whitespace=True`,
  `validate_assignment=True` (re-validate on attribute set), `use_enum_values=True`.
- `validate_assignment` matters: without it, `model.field = "garbage"` after construction
  is **not validated** on a mutable model.

## 7. Discriminated unions

```python
from typing import Annotated, Literal, Union
from pydantic import BaseModel, Field, TypeAdapter

class Cat(BaseModel):
    kind: Literal["cat"]
    lives: int = 9

class Dog(BaseModel):
    kind: Literal["dog"]
    good: bool = True

Pet = Annotated[Union[Cat, Dog], Field(discriminator="kind")]
pet = TypeAdapter(Pet).validate_python({"kind": "dog"})
```

- The discriminator field must be a `Literal` (or enum) in every member.
- Errors point at the failing member only ("Input tag 'fish' found using 'kind' does not
  match any of the expected tags"), instead of a wall of every-member-failed output.
- For computed tags, `Discriminator`/`Tag` (callable discriminators) exist — reach for
  them only when a plain field discriminator can't work.

## 8. Settings (pydantic-settings)

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="APP_", env_file=".env")

    database_url: str
    debug: bool = False

settings = Settings()  # reads APP_DATABASE_URL, APP_DEBUG; raises if required missing
```

- Separate package: `pip install pydantic-settings`. The v1 `pydantic.BaseSettings` import
  fails on v2 with an error telling you exactly this.
- Instantiate once at startup so missing config fails fast, not mid-request.
- Nested models map from env via `env_nested_delimiter="__"`.

## 9. Error handling

```python
from pydantic import ValidationError

try:
    user = User.model_validate(payload)
except ValidationError as e:
    for err in e.errors():
        # err["loc"]: tuple path, err["msg"]: human message, err["type"]: machine code
        log.warning("invalid %s: %s", ".".join(map(str, err["loc"])), err["msg"])
    raise HTTPException(422, detail=e.errors(include_url=False))
```

- `e.errors()` returns **all** failures, not just the first — report them all.
- `e.json()` is the serialized form; `include_url=False` drops the docs-link noise.
- Inside validators raise `ValueError` (or `AssertionError`); Pydantic wraps it into a
  `ValidationError` with the right `loc`. Never raise `ValidationError` yourself from a
  validator.
- `err["type"]` (`"missing"`, `"int_parsing"`, `"string_too_short"`, ...) is the stable
  key for programmatic handling; `msg` wording can change between minor versions.

## 10. Performance and structure notes

- Model classes and `TypeAdapter`s compile a Rust core schema at definition time — define
  at module level, never inside a hot function.
- `model_construct()` skips validation entirely — only for data you have *already*
  validated (e.g., rows from your own DB), and note it also skips defaults-with-validators.
- Forward references: quote the annotation and call `Model.model_rebuild()` after the
  referenced type exists (self-referential trees, plugin systems).
- v2 minor releases (2.5+) keep adding conveniences (`alias_generators`, JSON schema
  tweaks); the idioms above are stable across the whole 2.x line.
