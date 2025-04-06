`csp-bot` is a framework for building chat applications.

It is is composed of two major components:

- Engine: [csp](https://github.com/point72/csp) and [csp-gateway](https://github.com/point72/csp-gateway), a streaming, complex event processor core and corresponding application framework
- Configuration: [ccflow](https://github.com/point72/ccflow), a [Pydantic](https://docs.pydantic.dev/latest/)/[Hydra](https://hydra.cc) based extensible, composeable dependency injection and configuration framework

## Table of Contents

- [Table of Contents](#table-of-contents)
- [First Example](#first-example)
- [Commands](#commands)
- [Feature Matrix](#feature-matrix)

## First Example

```python
from typing import Mapping, Type
from csp_bot.structs import BotCommand, Message
from csp_bot.commands import ReplyToOtherCommand, BaseCommandModel, BaseCommand, mention_user


class HelloCommand(ReplyToOtherCommand):
    def command(self) -> str:
        return "hello"

    def name(self) -> str:
        return "Hello"

    def help(self) -> str:
        return "Say hello to the tagged users. Syntax: /hello [user tags]"

    def execute(self, command: BotCommand) -> Message:
        author = mention_user(command.source.id, command.backend)
        target = [mention_user(user.id, command.backend) for user in command.targets]
        message = f"{author} says hello to {' '.join(target)}!"
        return Message(
            msg=message,
            channel=command.channel,
            backend=command.backend,
        )


class HelloCommandModel(BaseCommandModel):
    command: Type[BaseCommand] = HelloCommand
```

## Commands

## Feature Matrix

| Backend  | Repo                                                                              | Official / Community Supported | Public Room | Private Room | User-iniated IM | Non user-initiated IM | Threads | Reactions | Attachments |
| :------- | :-------------------------------------------------------------------------------- | :----------------------------- | :---------- | :----------- | :-------------- | :-------------------- | :------ | :-------- | :---------- |
| Slack    | [point72/csp-adapter-slack](https://github.com/point72/csp-adapter-slack)         | Official                       | X           | X            | X               |                       | X       | X         |             |
| Symphony | [point72/csp-adapter-symphony](https://github.com/point72/csp-adapter-symphony)   | Official                       | X           | X            | X               |                       |         |           |             |
| Discord  | [timkpaine/csp-adapter-discord](https://github.com/timkpaine/csp-adapter-discord) | Community                      | X           | X            | X               |                       | X       | X         |             |
