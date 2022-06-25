
#### Classes

| Class | Description |
|-------|-------------|
| [`DirectoryResourceTest`](../docs/classes/Symfony/Component/Config/Tests/Resource/DirectoryResourceTest.md) | |
| [`FileExistenceResourceTest`](../docs/classes/Symfony/Component/Config/Tests/Resource/FileExistenceResourceTest.md) | |
| [`FileResourceTest`](../docs/classes/Symfony/Component/Config/Tests/Resource/FileResourceTest.md) | |
| [`ResourceStub`](../docs/classes/Symfony/Component/Config/Tests/Resource/ResourceStub.md) | |

### \Symfony\Component\Config\Tests\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`XmlUtilsTest`](../docs/classes/Symfony/Component/Config/Tests/Util/XmlUtilsTest.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`Validator`](../docs/classes/Symfony/Component/Config/Tests/Util/Validator.md) | |

### \Symfony\Component\Config\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`XmlUtils`](../docs/classes/Symfony/Component/Config/Util/XmlUtils.md) | XMLUtils is a bunch of utility methods to XML operations.|

### \Symfony\Component\Console

#### Classes

| Class | Description |
|-------|-------------|
| [`Application`](../docs/classes/Symfony/Component/Console/Application.md) | An Application is the container for a collection of commands.|
| [`ConsoleEvents`](../docs/classes/Symfony/Component/Console/ConsoleEvents.md) | Contains all events dispatched by an Application.|
| [`Shell`](../docs/classes/Symfony/Component/Console/Shell.md) | A Shell wraps an Application to add shell capabilities to it.|

### \Symfony\Component\Console\Command

#### Classes

| Class | Description |
|-------|-------------|
| [`Command`](../docs/classes/Symfony/Component/Console/Command/Command.md) | Base class for all commands.|
| [`HelpCommand`](../docs/classes/Symfony/Component/Console/Command/HelpCommand.md) | HelpCommand displays the help for a given command.|
| [`ListCommand`](../docs/classes/Symfony/Component/Console/Command/ListCommand.md) | ListCommand displays the list of all available commands for the application.|

### \Symfony\Component\Console\Descriptor

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`DescriptorInterface`](../docs/classes/Symfony/Component/Console/Descriptor/DescriptorInterface.md) | Descriptor interface.|

### \Symfony\Component\Console\Event

#### Classes

| Class | Description |
|-------|-------------|
| [`ConsoleCommandEvent`](../docs/classes/Symfony/Component/Console/Event/ConsoleCommandEvent.md) | Allows to do things before the command is executed, like skipping the command or changing the input.|
| [`ConsoleEvent`](../docs/classes/Symfony/Component/Console/Event/ConsoleEvent.md) | Allows to inspect input and output of a command.|
| [`ConsoleExceptionEvent`](../docs/classes/Symfony/Component/Console/Event/ConsoleExceptionEvent.md) | Allows to handle exception thrown in a command.|
| [`ConsoleTerminateEvent`](../docs/classes/Symfony/Component/Console/Event/ConsoleTerminateEvent.md) | Allows to manipulate the exit code of a command after its execution.|

### \Symfony\Component\Console\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`CommandNotFoundException`](../docs/classes/Symfony/Component/Console/Exception/CommandNotFoundException.md) | Represents an incorrect command name typed in the console.|
| [`InvalidArgumentException`](../docs/classes/Symfony/Component/Console/Exception/InvalidArgumentException.md) | |
| [`InvalidOptionException`](../docs/classes/Symfony/Component/Console/Exception/InvalidOptionException.md) | Represents an incorrect option name typed in the console.|
| [`LogicException`](../docs/classes/Symfony/Component/Console/Exception/LogicException.md) | |
| [`RuntimeException`](../docs/classes/Symfony/Component/Console/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Symfony/Component/Console/Exception/ExceptionInterface.md) | ExceptionInterface.|

### \Symfony\Component\Console\Formatter

#### Classes

| Class | Description |
|-------|-------------|
| [`OutputFormatter`](../docs/classes/Symfony/Component/Console/Formatter/OutputFormatter.md) | Formatter class for console output.|
| [`OutputFormatterStyle`](../docs/classes/Symfony/Component/Console/Formatter/OutputFormatterStyle.md) | Formatter style class for defining styles.|
| [`OutputFormatterStyleStack`](../docs/classes/Symfony/Component/Console/Formatter/OutputFormatterStyleStack.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`OutputFormatterInterface`](../docs/classes/Symfony/Component/Console/Formatter/OutputFormatterInterface.md) | Formatter interface for console output.|
| [`OutputFormatterStyleInterface`](../docs/classes/Symfony/Component/Console/Formatter/OutputFormatterStyleInterface.md) | Formatter style interface for defining styles.|

### \Symfony\Component\Console\Helper

#### Classes

| Class | Description |
|-------|-------------|
| [`DebugFormatterHelper`](../docs/classes/Symfony/Component/Console/Helper/DebugFormatterHelper.md) | Helps outputting debug information when running an external program from a command.|
| [`DescriptorHelper`](../docs/classes/Symfony/Component/Console/Helper/DescriptorHelper.md) | This class adds helper method to describe objects in various formats.|
| [`DialogHelper`](../docs/classes/Symfony/Component/Console/Helper/DialogHelper.md) | The Dialog class provides helpers to interact with the user.|
| [`FormatterHelper`](../docs/classes/Symfony/Component/Console/Helper/FormatterHelper.md) | The Formatter class provides helpers to format messages.|
| [`Helper`](../docs/classes/Symfony/Component/Console/Helper/Helper.md) | Helper is the base class for all helper classes.|
| [`HelperSet`](../docs/classes/Symfony/Component/Console/Helper/HelperSet.md) | HelperSet represents a set of helpers to be used with a command.|
| [`InputAwareHelper`](../docs/classes/Symfony/Component/Console/Helper/InputAwareHelper.md) | An implementation of InputAwareInterface for Helpers.|
| [`ProcessHelper`](../docs/classes/Symfony/Component/Console/Helper/ProcessHelper.md) | The ProcessHelper class provides helpers to run external processes.|
| [`ProgressBar`](../docs/classes/Symfony/Component/Console/Helper/ProgressBar.md) | The ProgressBar provides helpers to display progress output.|
| [`ProgressHelper`](../docs/classes/Symfony/Component/Console/Helper/ProgressHelper.md) | The Progress class provides helpers to display progress output.|
| [`ProgressIndicator`](../docs/classes/Symfony/Component/Console/Helper/ProgressIndicator.md) | |
| [`QuestionHelper`](../docs/classes/Symfony/Component/Console/Helper/QuestionHelper.md) | The QuestionHelper class provides helpers to interact with the user.|
| [`SymfonyQuestionHelper`](../docs/classes/Symfony/Component/Console/Helper/SymfonyQuestionHelper.md) | Symfony Style Guide compliant question helper.|
| [`Table`](../docs/classes/Symfony/Component/Console/Helper/Table.md) | Provides helpers to display a table.|
| [`TableCell`](../docs/classes/Symfony/Component/Console/Helper/TableCell.md) | |
| [`TableHelper`](../docs/classes/Symfony/Component/Console/Helper/TableHelper.md) | Provides helpers to display table output.|
| [`TableSeparator`](../docs/classes/Symfony/Component/Console/Helper/TableSeparator.md) | Marks a row as being a separator.|
| [`TableStyle`](../docs/classes/Symfony/Component/Console/Helper/TableStyle.md) | Defines the styles for a Table.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`HelperInterface`](../docs/classes/Symfony/Component/Console/Helper/HelperInterface.md) | HelperInterface is the interface all helpers must implement.|

### \Symfony\Component\Console\Input

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgvInput`](../docs/classes/Symfony/Component/Console/Input/ArgvInput.md) | ArgvInput represents an input coming from the CLI arguments.|
| [`ArrayInput`](../docs/classes/Symfony/Component/Console/Input/ArrayInput.md) | ArrayInput represents an input provided as an array.|
| [`Input`](../docs/classes/Symfony/Component/Console/Input/Input.md) | Input is the base class for all concrete Input classes.|
| [`InputArgument`](../docs/classes/Symfony/Component/Console/Input/InputArgument.md) | Represents a command line argument.|
| [`InputDefinition`](../docs/classes/Symfony/Component/Console/Input/InputDefinition.md) | A InputDefinition represents a set of valid command line arguments and options.|
| [`InputOption`](../docs/classes/Symfony/Component/Console/Input/InputOption.md) | Represents a command line option.|
| [`StringInput`](../docs/classes/Symfony/Component/Console/Input/StringInput.md) | StringInput represents an input provided as a string.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`InputAwareInterface`](../docs/classes/Symfony/Component/Console/Input/InputAwareInterface.md) | InputAwareInterface should be implemented by classes that depends on the<br />Console Input.|
| [`InputInterface`](../docs/classes/Symfony/Component/Console/Input/InputInterface.md) | InputInterface is the interface implemented by all input classes.|

### \Symfony\Component\Console\Logger

#### Classes

| Class | Description |
|-------|-------------|
| [`ConsoleLogger`](../docs/classes/Symfony/Component/Console/Logger/ConsoleLogger.md) | PSR-3 compliant console logger.|

### \Symfony\Component\Console\Output

#### Classes

| Class | Description |
|-------|-------------|
| [`BufferedOutput`](../docs/classes/Symfony/Component/Console/Output/BufferedOutput.md) | Base class for output classes.|
| [`ConsoleOutput`](../docs/classes/Symfony/Component/Console/Output/ConsoleOutput.md) | ConsoleOutput is the default class for all CLI output. It uses STDOUT.|
| [`NullOutput`](../docs/classes/Symfony/Component/Console/Output/NullOutput.md) | NullOutput suppresses all output.|
| [`Output`](../docs/classes/Symfony/Component/Console/Output/Output.md) | Base class for output classes.|
| [`StreamOutput`](../docs/classes/Symfony/Component/Console/Output/StreamOutput.md) | StreamOutput writes the output to a given stream.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ConsoleOutputInterface`](../docs/classes/Symfony/Component/Console/Output/ConsoleOutputInterface.md) | ConsoleOutputInterface is the interface implemented by ConsoleOutput class.|
| [`OutputInterface`](../docs/classes/Symfony/Component/Console/Output/OutputInterface.md) | OutputInterface is the interface implemented by all Output classes.|

### \Symfony\Component\Console\Question

#### Classes

| Class | Description |
|-------|-------------|
| [`ChoiceQuestion`](../docs/classes/Symfony/Component/Console/Question/ChoiceQuestion.md) | Represents a choice question.|
| [`ConfirmationQuestion`](../docs/classes/Symfony/Component/Console/Question/ConfirmationQuestion.md) | Represents a yes/no question.|
| [`Question`](../docs/classes/Symfony/Component/Console/Question/Question.md) | Represents a Question.|

### \Symfony\Component\Console\Style

#### Classes

| Class | Description |
|-------|-------------|
| [`OutputStyle`](../docs/classes/Symfony/Component/Console/Style/OutputStyle.md) | Decorates output to add console style guide helpers.|
| [`SymfonyStyle`](../docs/classes/Symfony/Component/Console/Style/SymfonyStyle.md) | Output decorator helpers for the Symfony Style Guide.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`StyleInterface`](../docs/classes/Symfony/Component/Console/Style/StyleInterface.md) | Output style helpers.|

### \Symfony\Component\Console\Tester

#### Classes

| Class | Description |
|-------|-------------|
| [`ApplicationTester`](../docs/classes/Symfony/Component/Console/Tester/ApplicationTester.md) | Eases the testing of console applications.|
| [`CommandTester`](../docs/classes/Symfony/Component/Console/Tester/CommandTester.md) | Eases the testing of console commands.|

### \Symfony\Component\Console\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`ApplicationTest`](../docs/classes/Symfony/Component/Console/Tests/ApplicationTest.md) | |
| [`CustomApplication`](../docs/classes/Symfony/Component/Console/Tests/CustomApplication.md) | An Application is the container for a collection of commands.|
| [`CustomDefaultCommandApplication`](../docs/classes/Symfony/Component/Console/Tests/CustomDefaultCommandApplication.md) | An Application is the container for a collection of commands.|

### \Symfony\Component\Console\Tests\Command

#### Classes

| Class | Description |
|-------|-------------|
| [`CommandTest`](../docs/classes/Symfony/Component/Console/Tests/Command/CommandTest.md) | |
| [`HelpCommandTest`](../docs/classes/Symfony/Component/Console/Tests/Command/HelpCommandTest.md) | |
| [`ListCommandTest`](../docs/classes/Symfony/Component/Console/Tests/Command/ListCommandTest.md) | |

### \Symfony\Component\Console\Tests\Descriptor

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractDescriptorTest`](../docs/classes/Symfony/Component/Console/Tests/Descriptor/AbstractDescriptorTest.md) | |
| [`JsonDescriptorTest`](../docs/classes/Symfony/Component/Console/Tests/Descriptor/JsonDescriptorTest.md) | |
| [`MarkdownDescriptorTest`](../docs/classes/Symfony/Component/Console/Tests/Descriptor/MarkdownDescriptorTest.md) | |
| [`ObjectsProvider`](../docs/classes/Symfony/Component/Console/Tests/Descriptor/ObjectsProvider.md) | |
| [`TextDescriptorTest`](../docs/classes/Symfony/Component/Console/Tests/Descriptor/TextDescriptorTest.md) | |
| [`XmlDescriptorTest`](../docs/classes/Symfony/Component/Console/Tests/Descriptor/XmlDescriptorTest.md) | |

### \Symfony\Component\Console\Tests\Fixtures

#### Classes

| Class | Description |
|-------|-------------|
| [`DescriptorApplication1`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DescriptorApplication1.md) | An Application is the container for a collection of commands.|
| [`DescriptorApplication2`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DescriptorApplication2.md) | An Application is the container for a collection of commands.|
| [`DescriptorApplicationMbString`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DescriptorApplicationMbString.md) | An Application is the container for a collection of commands.|
| [`DescriptorCommand1`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DescriptorCommand1.md) | Base class for all commands.|
| [`DescriptorCommand2`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DescriptorCommand2.md) | Base class for all commands.|
| [`DescriptorCommandMbString`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DescriptorCommandMbString.md) | Base class for all commands.|
| [`DummyOutput`](../docs/classes/Symfony/Component/Console/Tests/Fixtures/DummyOutput.md) | Dummy output.|

### \Symfony\Component\Console\Tests\Formatter

#### Classes

| Class | Description |
|-------|-------------|
| [`OutputFormatterStyleStackTest`](../docs/classes/Symfony/Component/Console/Tests/Formatter/OutputFormatterStyleStackTest.md) | |
| [`OutputFormatterStyleTest`](../docs/classes/Symfony/Component/Console/Tests/Formatter/OutputFormatterStyleTest.md) | |
| [`OutputFormatterTest`](../docs/classes/Symfony/Component/Console/Tests/Formatter/OutputFormatterTest.md) | |
| [`TableCell`](../docs/classes/Symfony/Component/Console/Tests/Formatter/TableCell.md) | |

### \Symfony\Component\Console\Tests\Helper

#### Classes

| Class | Description |
|-------|-------------|
| [`AutocompleteValues`](../docs/classes/Symfony/Component/Console/Tests/Helper/AutocompleteValues.md) | |
| [`FormatterHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/FormatterHelperTest.md) | |
| [`HelperSetTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/HelperSetTest.md) | |
| [`HelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/HelperTest.md) | |
| [`LegacyDialogHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/LegacyDialogHelperTest.md) | |
| [`LegacyProgressHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/LegacyProgressHelperTest.md) | |
| [`LegacyTableHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/LegacyTableHelperTest.md) | |
| [`ProcessHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/ProcessHelperTest.md) | |
| [`ProgressBarTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/ProgressBarTest.md) | |
| [`ProgressIndicatorTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/ProgressIndicatorTest.md) | |
| [`QuestionHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/QuestionHelperTest.md) | |
| [`SymfonyQuestionHelperTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/SymfonyQuestionHelperTest.md) | |
| [`TableStyleTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/TableStyleTest.md) | |
| [`TableTest`](../docs/classes/Symfony/Component/Console/Tests/Helper/TableTest.md) | |

### \Symfony\Component\Console\Tests\Input

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgvInputTest`](../docs/classes/Symfony/Component/Console/Tests/Input/ArgvInputTest.md) | |
| [`ArrayInputTest`](../docs/classes/Symfony/Component/Console/Tests/Input/ArrayInputTest.md) | |
| [`InputArgumentTest`](../docs/classes/Symfony/Component/Console/Tests/Input/InputArgumentTest.md) | |
| [`InputDefinitionTest`](../docs/classes/Symfony/Component/Console/Tests/Input/InputDefinitionTest.md) | |
| [`InputOptionTest`](../docs/classes/Symfony/Component/Console/Tests/Input/InputOptionTest.md) | |
| [`InputTest`](../docs/classes/Symfony/Component/Console/Tests/Input/InputTest.md) | |
| [`StringInputTest`](../docs/classes/Symfony/Component/Console/Tests/Input/StringInputTest.md) | |

### \Symfony\Component\Console\Tests\Logger

#### Classes

| Class | Description |
|-------|-------------|
| [`ConsoleLoggerTest`](../docs/classes/Symfony/Component/Console/Tests/Logger/ConsoleLoggerTest.md) | Console logger test.|
| [`DummyTest`](../docs/classes/Symfony/Component/Console/Tests/Logger/DummyTest.md) | |

### \Symfony\Component\Console\Tests\Output

#### Classes

| Class | Description |
|-------|-------------|
| [`ConsoleOutputTest`](../docs/classes/Symfony/Component/Console/Tests/Output/ConsoleOutputTest.md) | |
| [`NullOutputTest`](../docs/classes/Symfony/Component/Console/Tests/Output/NullOutputTest.md) | |
| [`OutputTest`](../docs/classes/Symfony/Component/Console/Tests/Output/OutputTest.md) | |
| [`StreamOutputTest`](../docs/classes/Symfony/Component/Console/Tests/Output/StreamOutputTest.md) | |
| [`TestOutput`](../docs/classes/Symfony/Component/Console/Tests/Output/TestOutput.md) | Base class for output classes.|

### \Symfony\Component\Console\Tests\Style

#### Classes

| Class | Description |
|-------|-------------|
| [`SymfonyStyleTest`](../docs/classes/Symfony/Component/Console/Tests/Style/SymfonyStyleTest.md) | |
| [`SymfonyStyleWithForcedLineLength`](../docs/classes/Symfony/Component/Console/Tests/Style/SymfonyStyleWithForcedLineLength.md) | Use this class in tests to force the line length<br />and ensure a consistent output for expectations.|

### \Symfony\Component\Console\Tests\Tester

#### Classes

| Class | Description |
|-------|-------------|
| [`ApplicationTesterTest`](../docs/classes/Symfony/Component/Console/Tests/Tester/ApplicationTesterTest.md) | |
| [`CommandTesterTest`](../docs/classes/Symfony/Component/Console/Tests/Tester/CommandTesterTest.md) | |

### \Symfony\Component\Debug

#### Classes

| Class | Description |
|-------|-------------|
| [`BufferingLogger`](../docs/classes/Symfony/Component/Debug/BufferingLogger.md) | A buffering logger that stacks logs for later.|
| [`Debug`](../docs/classes/Symfony/Component/Debug/Debug.md) | Registers all the debug tools.|
| [`DebugClassLoader`](../docs/classes/Symfony/Component/Debug/DebugClassLoader.md) | Autoloader checking if the class is really defined in the file found.|
| [`ErrorHandler`](../docs/classes/Symfony/Component/Debug/ErrorHandler.md) | A generic ErrorHandler for the PHP engine.|
| [`ExceptionHandler`](../docs/classes/Symfony/Component/Debug/ExceptionHandler.md) | ExceptionHandler converts an exception to a Response object.|

### \Symfony\Component\Debug\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`ClassNotFoundException`](../docs/classes/Symfony/Component/Debug/Exception/ClassNotFoundException.md) | Class (or Trait or Interface) Not Found Exception.|
| [`ContextErrorException`](../docs/classes/Symfony/Component/Debug/Exception/ContextErrorException.md) | Error Exception with Variable Context.|
| [`FatalErrorException`](../docs/classes/Symfony/Component/Debug/Exception/FatalErrorException.md) | Fatal Error Exception.|
| [`FatalThrowableError`](../docs/classes/Symfony/Component/Debug/Exception/FatalThrowableError.md) | Fatal Throwable Error.|
| [`FlattenException`](../docs/classes/Symfony/Component/Debug/Exception/FlattenException.md) | FlattenException wraps a PHP Exception to be able to serialize it.|
| [`OutOfMemoryException`](../docs/classes/Symfony/Component/Debug/Exception/OutOfMemoryException.md) | Out of memory exception.|
| [`UndefinedFunctionException`](../docs/classes/Symfony/Component/Debug/Exception/UndefinedFunctionException.md) | Undefined Function Exception.|
| [`UndefinedMethodException`](../docs/classes/Symfony/Component/Debug/Exception/UndefinedMethodException.md) | Undefined Method Exception.|

### \Symfony\Component\Debug\FatalErrorHandler

#### Classes

| Class | Description |
|-------|-------------|
| [`ClassNotFoundFatalErrorHandler`](../docs/classes/Symfony/Component/Debug/FatalErrorHandler/ClassNotFoundFatalErrorHandler.md) | ErrorHandler for classes that do not exist.|
| [`UndefinedFunctionFatalErrorHandler`](../docs/classes/Symfony/Component/Debug/FatalErrorHandler/UndefinedFunctionFatalErrorHandler.md) | ErrorHandler for undefined functions.|
| [`UndefinedMethodFatalErrorHandler`](../docs/classes/Symfony/Component/Debug/FatalErrorHandler/UndefinedMethodFatalErrorHandler.md) | ErrorHandler for undefined methods.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FatalErrorHandlerInterface`](../docs/classes/Symfony/Component/Debug/FatalErrorHandler/FatalErrorHandlerInterface.md) | Attempts to convert fatal errors to exceptions.|

### \Symfony\Component\Debug\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`ClassLoader`](../docs/classes/Symfony/Component/Debug/Tests/ClassLoader.md) | |
| [`DebugClassLoaderTest`](../docs/classes/Symfony/Component/Debug/Tests/DebugClassLoaderTest.md) | |
| [`ErrorHandlerTest`](../docs/classes/Symfony/Component/Debug/Tests/ErrorHandlerTest.md) | ErrorHandlerTest.|
| [`ExceptionHandlerTest`](../docs/classes/Symfony/Component/Debug/Tests/ExceptionHandlerTest.md) | |
| [`MockExceptionHandler`](../docs/classes/Symfony/Component/Debug/Tests/MockExceptionHandler.md) | ExceptionHandler converts an exception to a Response object.|

### \Symfony\Component\Debug\Tests\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`FlattenExceptionTest`](../docs/classes/Symfony/Component/Debug/Tests/Exception/FlattenExceptionTest.md) | |

### \Symfony\Component\Debug\Tests\FatalErrorHandler

#### Classes

| Class | Description |
|-------|-------------|
| [`ClassNotFoundFatalErrorHandlerTest`](../docs/classes/Symfony/Component/Debug/Tests/FatalErrorHandler/ClassNotFoundFatalErrorHandlerTest.md) | |
| [`UndefinedFunctionFatalErrorHandlerTest`](../docs/classes/Symfony/Component/Debug/Tests/FatalErrorHandler/UndefinedFunctionFatalErrorHandlerTest.md) | |
| [`UndefinedMethodFatalErrorHandlerTest`](../docs/classes/Symfony/Component/Debug/Tests/FatalErrorHandler/UndefinedMethodFatalErrorHandlerTest.md) | |

### \Symfony\Component\Debug\Tests\Fixtures

#### Classes

| Class | Description |
|-------|-------------|
| [`CaseMismatch`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/CaseMismatch.md) | |
| [`DeprecatedClass`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/DeprecatedClass.md) | |
| [`NotPSR0`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/NotPSR0.md) | |
| [`NotPSR0bis`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/NotPSR0bis.md) | |
| [`PSR4CaseMismatch`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/PSR4CaseMismatch.md) | |
| [`ToStringThrower`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/ToStringThrower.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`DeprecatedInterface`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/DeprecatedInterface.md) | |
| [`NonDeprecatedInterface`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures/NonDeprecatedInterface.md) | |

### \Symfony\Component\Debug\Tests\Fixtures2

#### Classes

| Class | Description |
|-------|-------------|
| [`RequiredTwice`](../docs/classes/Symfony/Component/Debug/Tests/Fixtures2/RequiredTwice.md) | |

### \Symfony\Component\EventDispatcher

#### Classes

| Class | Description |
|-------|-------------|
| [`ContainerAwareEventDispatcher`](../docs/classes/Symfony/Component/EventDispatcher/ContainerAwareEventDispatcher.md) | Lazily loads listeners and subscribers from the dependency injection<br />container.|
| [`Event`](../docs/classes/Symfony/Component/EventDispatcher/Event.md) | Event is the base class for classes containing event data.|
| [`EventDispatcher`](../docs/classes/Symfony/Component/EventDispatcher/EventDispatcher.md) | The EventDispatcherInterface is the central point of Symfony&#039;s event listener system.|
| [`GenericEvent`](../docs/classes/Symfony/Component/EventDispatcher/GenericEvent.md) | Event encapsulation class.|
| [`ImmutableEventDispatcher`](../docs/classes/Symfony/Component/EventDispatcher/ImmutableEventDispatcher.md) | A read-only proxy for an event dispatcher.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`EventDispatcherInterface`](../docs/classes/Symfony/Component/EventDispatcher/EventDispatcherInterface.md) | The EventDispatcherInterface is the central point of Symfony&#039;s event listener system.|
| [`EventSubscriberInterface`](../docs/classes/Symfony/Component/EventDispatcher/EventSubscriberInterface.md) | An EventSubscriber knows himself what events he is interested in.|

### \Symfony\Component\EventDispatcher\Debug

#### Classes

| Class | Description |
|-------|-------------|
| [`TraceableEventDispatcher`](../docs/classes/Symfony/Component/EventDispatcher/Debug/TraceableEventDispatcher.md) | Collects some data about event listeners.|
| [`WrappedListener`](../docs/classes/Symfony/Component/EventDispatcher/Debug/WrappedListener.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`TraceableEventDispatcherInterface`](../docs/classes/Symfony/Component/EventDispatcher/Debug/TraceableEventDispatcherInterface.md) | The EventDispatcherInterface is the central point of Symfony&#039;s event listener system.|

### \Symfony\Component\EventDispatcher\DependencyInjection

#### Classes

| Class | Description |
|-------|-------------|
| [`RegisterListenersPass`](../docs/classes/Symfony/Component/EventDispatcher/DependencyInjection/RegisterListenersPass.md) | Compiler pass to register tagged services for an event dispatcher.|

### \Symfony\Component\EventDispatcher\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractEventDispatcherTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/AbstractEventDispatcherTest.md) | |
| [`CallableClass`](../docs/classes/Symfony/Component/EventDispatcher/Tests/CallableClass.md) | |
| [`ContainerAwareEventDispatcherTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/ContainerAwareEventDispatcherTest.md) | |
| [`EventDispatcherTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/EventDispatcherTest.md) | |
| [`EventTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/EventTest.md) | Test class for Event.|
| [`GenericEventTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/GenericEventTest.md) | Test class for Event.|
| [`ImmutableEventDispatcherTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/ImmutableEventDispatcherTest.md) | |
| [`Service`](../docs/classes/Symfony/Component/EventDispatcher/Tests/Service.md) | |
| [`SubscriberService`](../docs/classes/Symfony/Component/EventDispatcher/Tests/SubscriberService.md) | |
| [`TestEventListener`](../docs/classes/Symfony/Component/EventDispatcher/Tests/TestEventListener.md) | |
| [`TestEventSubscriber`](../docs/classes/Symfony/Component/EventDispatcher/Tests/TestEventSubscriber.md) | |
| [`TestEventSubscriberWithMultipleListeners`](../docs/classes/Symfony/Component/EventDispatcher/Tests/TestEventSubscriberWithMultipleListeners.md) | |
| [`TestEventSubscriberWithPriorities`](../docs/classes/Symfony/Component/EventDispatcher/Tests/TestEventSubscriberWithPriorities.md) | |
| [`TestWithDispatcher`](../docs/classes/Symfony/Component/EventDispatcher/Tests/TestWithDispatcher.md) | |

### \Symfony\Component\EventDispatcher\Tests\Debug

#### Classes

| Class | Description |
|-------|-------------|
| [`EventSubscriber`](../docs/classes/Symfony/Component/EventDispatcher/Tests/Debug/EventSubscriber.md) | |
| [`TraceableEventDispatcherTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/Debug/TraceableEventDispatcherTest.md) | |

### \Symfony\Component\EventDispatcher\Tests\DependencyInjection

#### Classes

| Class | Description |
|-------|-------------|
| [`RegisterListenersPassTest`](../docs/classes/Symfony/Component/EventDispatcher/Tests/DependencyInjection/RegisterListenersPassTest.md) | |
| [`SubscriberService`](../docs/classes/Symfony/Component/EventDispatcher/Tests/DependencyInjection/SubscriberService.md) | |

### \Symfony\Component\Filesystem

#### Classes

| Class | Description |
|-------|-------------|
| [`Filesystem`](../docs/classes/Symfony/Component/Filesystem/Filesystem.md) | Provides basic utility to manipulate the file system.|
| [`LockHandler`](../docs/classes/Symfony/Component/Filesystem/LockHandler.md) | LockHandler class provides a simple abstraction to lock anything by means of<br />a file lock.|

### \Symfony\Component\Filesystem\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`FileNotFoundException`](../docs/classes/Symfony/Component/Filesystem/Exception/FileNotFoundException.md) | Exception class thrown when a file couldn&#039;t be found.|
| [`IOException`](../docs/classes/Symfony/Component/Filesystem/Exception/IOException.md) | Exception class thrown when a filesystem operation failure happens.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Symfony/Component/Filesystem/Exception/ExceptionInterface.md) | Exception interface for all exceptions thrown by the component.|
| [`IOExceptionInterface`](../docs/classes/Symfony/Component/Filesystem/Exception/IOExceptionInterface.md) | IOException interface for file and input/output stream related exceptions thrown by the component.|

### \Symfony\Component\Filesystem\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`ExceptionTest`](../docs/classes/Symfony/Component/Filesystem/Tests/ExceptionTest.md) | Test class for Filesystem.|
| [`FilesystemTest`](../docs/classes/Symfony/Component/Filesystem/Tests/FilesystemTest.md) | Test class for Filesystem.|
| [`FilesystemTestCase`](../docs/classes/Symfony/Component/Filesystem/Tests/FilesystemTestCase.md) | |
| [`LockHandlerTest`](../docs/classes/Symfony/Component/Filesystem/Tests/LockHandlerTest.md) | |

### \Symfony\Component\Filesystem\Tests\Fixtures\MockStream

#### Classes

| Class | Description |
|-------|-------------|
| [`MockStream`](../docs/classes/Symfony/Component/Filesystem/Tests/Fixtures/MockStream/MockStream.md) | Mock stream class to be used with stream_wrapper_register.|

### \Symfony\Component\Finder

#### Classes

| Class | Description |
|-------|-------------|
| [`Finder`](../docs/classes/Symfony/Component/Finder/Finder.md) | Finder allows to build rules to find files and directories.|
| [`Glob`](../docs/classes/Symfony/Component/Finder/Glob.md) | Glob matches globbing patterns against text.|
| [`SplFileInfo`](../docs/classes/Symfony/Component/Finder/SplFileInfo.md) | Extends \SplFileInfo to support relative paths.|

### \Symfony\Component\Finder\Adapter

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractAdapter`](../docs/classes/Symfony/Component/Finder/Adapter/AbstractAdapter.md) | Interface for finder engine implementations.|
| [`AbstractFindAdapter`](../docs/classes/Symfony/Component/Finder/Adapter/AbstractFindAdapter.md) | Shell engine implementation using GNU find command.|
| [`BsdFindAdapter`](../docs/classes/Symfony/Component/Finder/Adapter/BsdFindAdapter.md) | Shell engine implementation using BSD find command.|
| [`GnuFindAdapter`](../docs/classes/Symfony/Component/Finder/Adapter/GnuFindAdapter.md) | Shell engine implementation using GNU find command.|
| [`PhpAdapter`](../docs/classes/Symfony/Component/Finder/Adapter/PhpAdapter.md) | PHP finder engine implementation.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`AdapterInterface`](../docs/classes/Symfony/Component/Finder/Adapter/AdapterInterface.md) | |

### \Symfony\Component\Finder\Comparator

#### Classes

| Class | Description |
|-------|-------------|
| [`Comparator`](../docs/classes/Symfony/Component/Finder/Comparator/Comparator.md) | Comparator.|
| [`DateComparator`](../docs/classes/Symfony/Component/Finder/Comparator/DateComparator.md) | DateCompare compiles date comparisons.|
| [`NumberComparator`](../docs/classes/Symfony/Component/Finder/Comparator/NumberComparator.md) | NumberComparator compiles a simple comparison to an anonymous<br />subroutine, which you can call with a value to be tested again.|

### \Symfony\Component\Finder\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`AccessDeniedException`](../docs/classes/Symfony/Component/Finder/Exception/AccessDeniedException.md) | |
| [`AdapterFailureException`](../docs/classes/Symfony/Component/Finder/Exception/AdapterFailureException.md) | Base exception for all adapter failures.|
| [`OperationNotPermitedException`](../docs/classes/Symfony/Component/Finder/Exception/OperationNotPermitedException.md) | Base exception for all adapter failures.|
| [`ShellCommandFailureException`](../docs/classes/Symfony/Component/Finder/Exception/ShellCommandFailureException.md) | Base exception for all adapter failures.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Symfony/Component/Finder/Exception/ExceptionInterface.md) | |

### \Symfony\Component\Finder\Expression

#### Classes

| Class | Description |
|-------|-------------|
| [`Expression`](../docs/classes/Symfony/Component/Finder/Expression/Expression.md) | |
| [`Glob`](../docs/classes/Symfony/Component/Finder/Expression/Glob.md) | |
| [`Regex`](../docs/classes/Symfony/Component/Finder/Expression/Regex.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ValueInterface`](../docs/classes/Symfony/Component/Finder/Expression/ValueInterface.md) | |

### \Symfony\Component\Finder\Iterator

#### Classes

| Class | Description |
|-------|-------------|
| [`CustomFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/CustomFilterIterator.md) | CustomFilterIterator filters files by applying anonymous functions.|
| [`DateRangeFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/DateRangeFilterIterator.md) | DateRangeFilterIterator filters out files that are not in the given date range (last modified dates).|
| [`DepthRangeFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/DepthRangeFilterIterator.md) | DepthRangeFilterIterator limits the directory depth.|
| [`ExcludeDirectoryFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/ExcludeDirectoryFilterIterator.md) | ExcludeDirectoryFilterIterator filters out directories.|
| [`FilePathsIterator`](../docs/classes/Symfony/Component/Finder/Iterator/FilePathsIterator.md) | Iterate over shell command result.|
| [`FileTypeFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/FileTypeFilterIterator.md) | FileTypeFilterIterator only keeps files, directories, or both.|
| [`FilecontentFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/FilecontentFilterIterator.md) | FilecontentFilterIterator filters files by their contents using patterns (regexps or strings).|
| [`FilenameFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/FilenameFilterIterator.md) | FilenameFilterIterator filters files by patterns (a regexp, a glob, or a string).|
| [`FilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/FilterIterator.md) | This iterator just overrides the rewind method in order to correct a PHP bug,<br />which existed before version 5.5.23/5.6.7.|
| [`MultiplePcreFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/MultiplePcreFilterIterator.md) | MultiplePcreFilterIterator filters files using patterns (regexps, globs or strings).|
| [`PathFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/PathFilterIterator.md) | PathFilterIterator filters files by path patterns (e.g. some/special/dir).|
| [`RecursiveDirectoryIterator`](../docs/classes/Symfony/Component/Finder/Iterator/RecursiveDirectoryIterator.md) | Extends the \RecursiveDirectoryIterator to support relative paths.|
| [`SizeRangeFilterIterator`](../docs/classes/Symfony/Component/Finder/Iterator/SizeRangeFilterIterator.md) | SizeRangeFilterIterator filters out files that are not in the given size range.|
| [`SortableIterator`](../docs/classes/Symfony/Component/Finder/Iterator/SortableIterator.md) | SortableIterator applies a sort on a given Iterator.|

### \Symfony\Component\Finder\Shell

#### Classes

| Class | Description |
|-------|-------------|
| [`Command`](../docs/classes/Symfony/Component/Finder/Shell/Command.md) | |
| [`Shell`](../docs/classes/Symfony/Component/Finder/Shell/Shell.md) | |

### \Symfony\Component\Finder\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`BsdFinderTest`](../docs/classes/Symfony/Component/Finder/Tests/BsdFinderTest.md) | |
| [`FinderTest`](../docs/classes/Symfony/Component/Finder/Tests/FinderTest.md) | |
| [`GlobTest`](../docs/classes/Symfony/Component/Finder/Tests/GlobTest.md) | |
| [`GnuFinderTest`](../docs/classes/Symfony/Component/Finder/Tests/GnuFinderTest.md) | |
| [`PhpFinderTest`](../docs/classes/Symfony/Component/Finder/Tests/PhpFinderTest.md) | |

### \Symfony\Component\Finder\Tests\Comparator

#### Classes

| Class | Description |
|-------|-------------|
| [`ComparatorTest`](../docs/classes/Symfony/Component/Finder/Tests/Comparator/ComparatorTest.md) | |
| [`DateComparatorTest`](../docs/classes/Symfony/Component/Finder/Tests/Comparator/DateComparatorTest.md) | |
| [`NumberComparatorTest`](../docs/classes/Symfony/Component/Finder/Tests/Comparator/NumberComparatorTest.md) | |

### \Symfony\Component\Finder\Tests\Expression

#### Classes

| Class | Description |
|-------|-------------|
| [`ExpressionTest`](../docs/classes/Symfony/Component/Finder/Tests/Expression/ExpressionTest.md) | |
| [`GlobTest`](../docs/classes/Symfony/Component/Finder/Tests/Expression/GlobTest.md) | |
| [`RegexTest`](../docs/classes/Symfony/Component/Finder/Tests/Expression/RegexTest.md) | |

### \Symfony\Component\Finder\Tests\FakeAdapter

#### Classes

| Class | Description |
|-------|-------------|
| [`DummyAdapter`](../docs/classes/Symfony/Component/Finder/Tests/FakeAdapter/DummyAdapter.md) | Interface for finder engine implementations.|
| [`FailingAdapter`](../docs/classes/Symfony/Component/Finder/Tests/FakeAdapter/FailingAdapter.md) | Interface for finder engine implementations.|
| [`NamedAdapter`](../docs/classes/Symfony/Component/Finder/Tests/FakeAdapter/NamedAdapter.md) | Interface for finder engine implementations.|
| [`UnsupportedAdapter`](../docs/classes/Symfony/Component/Finder/Tests/FakeAdapter/UnsupportedAdapter.md) | Interface for finder engine implementations.|

### \Symfony\Component\Finder\Tests\Iterator

#### Classes

| Class | Description |
|-------|-------------|
| [`CustomFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/CustomFilterIteratorTest.md) | |
| [`DateRangeFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/DateRangeFilterIteratorTest.md) | |
| [`DepthRangeFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/DepthRangeFilterIteratorTest.md) | |
| [`ExcludeDirectoryFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/ExcludeDirectoryFilterIteratorTest.md) | |
| [`FilePathsIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/FilePathsIteratorTest.md) | |
| [`FileTypeFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/FileTypeFilterIteratorTest.md) | |
| [`FilecontentFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/FilecontentFilterIteratorTest.md) | |
| [`FilenameFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/FilenameFilterIteratorTest.md) | |
| [`FilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/FilterIteratorTest.md) | |
| [`InnerNameIterator`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/InnerNameIterator.md) | |
| [`InnerSizeIterator`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/InnerSizeIterator.md) | |
| [`InnerTypeIterator`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/InnerTypeIterator.md) | |
| [`Iterator`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/Iterator.md) | |
| [`IteratorTestCase`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/IteratorTestCase.md) | |
| [`MockFileListIterator`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/MockFileListIterator.md) | |
| [`MockSplFileInfo`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/MockSplFileInfo.md) | |
| [`MultiplePcreFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/MultiplePcreFilterIteratorTest.md) | |
| [`PathFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/PathFilterIteratorTest.md) | |
| [`RealIteratorTestCase`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/RealIteratorTestCase.md) | |
| [`RecursiveDirectoryIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/RecursiveDirectoryIteratorTest.md) | |
| [`SizeRangeFilterIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/SizeRangeFilterIteratorTest.md) | |
| [`SortableIteratorTest`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/SortableIteratorTest.md) | |
| [`TestMultiplePcreFilterIterator`](../docs/classes/Symfony/Component/Finder/Tests/Iterator/TestMultiplePcreFilterIterator.md) | MultiplePcreFilterIterator filters files using patterns (regexps, globs or strings).|

### \Symfony\Component\Finder\Tests\Shell

#### Classes

| Class | Description |
|-------|-------------|
| [`CommandTest`](../docs/classes/Symfony/Component/Finder/Tests/Shell/CommandTest.md) | |

### \Symfony\Component\Process

#### Classes

| Class | Description |
|-------|-------------|
| [`ExecutableFinder`](../docs/classes/Symfony/Component/Process/ExecutableFinder.md) | Generic executable finder.|
| [`PhpExecutableFinder`](../docs/classes/Symfony/Component/Process/PhpExecutableFinder.md) | An executable finder specifically designed for the PHP executable.|
| [`PhpProcess`](../docs/classes/Symfony/Component/Process/PhpProcess.md) | PhpProcess runs a PHP script in an independent process.|
| [`Process`](../docs/classes/Symfony/Component/Process/Process.md) | Process is a thin wrapper around proc_* functions to easily<br />start independent PHP processes.|
| [`ProcessBuilder`](../docs/classes/Symfony/Component/Process/ProcessBuilder.md) | |
| [`ProcessUtils`](../docs/classes/Symfony/Component/Process/ProcessUtils.md) | ProcessUtils is a bunch of utility methods.|

### \Symfony\Component\Process\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`InvalidArgumentException`](../docs/classes/Symfony/Component/Process/Exception/InvalidArgumentException.md) | InvalidArgumentException for the Process Component.|
| [`LogicException`](../docs/classes/Symfony/Component/Process/Exception/LogicException.md) | LogicException for the Process Component.|
| [`ProcessFailedException`](../docs/classes/Symfony/Component/Process/Exception/ProcessFailedException.md) | Exception for failed processes.|
| [`ProcessTimedOutException`](../docs/classes/Symfony/Component/Process/Exception/ProcessTimedOutException.md) | Exception that is thrown when a process times out.|
| [`RuntimeException`](../docs/classes/Symfony/Component/Process/Exception/RuntimeException.md) | RuntimeException for the Process Component.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Symfony/Component/Process/Exception/ExceptionInterface.md) | Marker Interface for the Process Component.|

### \Symfony\Component\Process\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`ExecutableFinderTest`](../docs/classes/Symfony/Component/Process/Tests/ExecutableFinderTest.md) | |
| [`NonStringifiable`](../docs/classes/Symfony/Component/Process/Tests/NonStringifiable.md) | |
| [`PhpExecutableFinderTest`](../docs/classes/Symfony/Component/Process/Tests/PhpExecutableFinderTest.md) | |
| [`PhpProcessTest`](../docs/classes/Symfony/Component/Process/Tests/PhpProcessTest.md) | |
| [`ProcessBuilderTest`](../docs/classes/Symfony/Component/Process/Tests/ProcessBuilderTest.md) | |
| [`ProcessFailedExceptionTest`](../docs/classes/Symfony/Component/Process/Tests/ProcessFailedExceptionTest.md) | |
| [`ProcessTest`](../docs/classes/Symfony/Component/Process/Tests/ProcessTest.md) | |
| [`ProcessUtilsTest`](../docs/classes/Symfony/Component/Process/Tests/ProcessUtilsTest.md) | |
| [`Stringifiable`](../docs/classes/Symfony/Component/Process/Tests/Stringifiable.md) | |

### \Symfony\Component\Stopwatch

#### Classes

| Class | Description |
|-------|-------------|
| [`Section`](../docs/classes/Symfony/Component/Stopwatch/Section.md) | Stopwatch section.|
| [`Stopwatch`](../docs/classes/Symfony/Component/Stopwatch/Stopwatch.md) | Stopwatch provides a way to profile code.|
| [`StopwatchEvent`](../docs/classes/Symfony/Component/Stopwatch/StopwatchEvent.md) | Represents an Event managed by Stopwatch.|
| [`StopwatchPeriod`](../docs/classes/Symfony/Component/Stopwatch/StopwatchPeriod.md) | Represents an Period for an Event.|

### \Symfony\Component\Stopwatch\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`StopwatchEventTest`](../docs/classes/Symfony/Component/Stopwatch/Tests/StopwatchEventTest.md) | StopwatchEventTest.|
| [`StopwatchTest`](../docs/classes/Symfony/Component/Stopwatch/Tests/StopwatchTest.md) | StopwatchTest.|

### \Symfony\Component\Translation

#### Classes

| Class | Description |
|-------|-------------|
| [`DataCollectorTranslator`](../docs/classes/Symfony/Component/Translation/DataCollectorTranslator.md) | |
| [`IdentityTranslator`](../docs/classes/Symfony/Component/Translation/IdentityTranslator.md) | IdentityTranslator does not translate anything.|
| [`Interval`](../docs/classes/Symfony/Component/Translation/Interval.md) | Tests if a given number belongs to a given math interval.|
| [`LoggingTranslator`](../docs/classes/Symfony/Component/Translation/LoggingTranslator.md) | |
| [`MessageCatalogue`](../docs/classes/Symfony/Component/Translation/MessageCatalogue.md) | MessageCatalogue.|
| [`MessageSelector`](../docs/classes/Symfony/Component/Translation/MessageSelector.md) | MessageSelector.|
| [`PluralizationRules`](../docs/classes/Symfony/Component/Translation/PluralizationRules.md) | Returns the plural rules for a given locale.|
| [`Translator`](../docs/classes/Symfony/Component/Translation/Translator.md) | Translator.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`MessageCatalogueInterface`](../docs/classes/Symfony/Component/Translation/MessageCatalogueInterface.md) | MessageCatalogueInterface.|
| [`MetadataAwareInterface`](../docs/classes/Symfony/Component/Translation/MetadataAwareInterface.md) | MetadataAwareInterface.|
| [`TranslatorBagInterface`](../docs/classes/Symfony/Component/Translation/TranslatorBagInterface.md) | TranslatorBagInterface.|
| [`TranslatorInterface`](../docs/classes/Symfony/Component/Translation/TranslatorInterface.md) | TranslatorInterface.|

### \Symfony\Component\Translation\Catalogue

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractOperation`](../docs/classes/Symfony/Component/Translation/Catalogue/AbstractOperation.md) | Base catalogues binary operation class.|
| [`MergeOperation`](../docs/classes/Symfony/Component/Translation/Catalogue/MergeOperation.md) | Merge operation between two catalogues as follows:<br />all = source ∪ target = {x: x ∈ source ∨ x ∈ target}<br />new = all ∖ source = {x: x ∈ target ∧ x ∉ source}<br />obsolete = source ∖ all = {x: x ∈ source ∧ x ∉ source ∧ x ∉ target} = ∅<br />Basically, the result contains messages from both catalogues.|
| [`TargetOperation`](../docs/classes/Symfony/Component/Translation/Catalogue/TargetOperation.md) | Target operation between two catalogues:<br />intersection = source ∩ target = {x: x ∈ source ∧ x ∈ target}<br />all = intersection ∪ (target ∖ intersection) = target<br />new = all ∖ source = {x: x ∈ target ∧ x ∉ source}<br />obsolete = source ∖ all = source ∖ target = {x: x ∈ source ∧ x ∉ target}<br />Basically, the result contains messages from the target catalogue.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`OperationInterface`](../docs/classes/Symfony/Component/Translation/Catalogue/OperationInterface.md) | Represents an operation on catalogue(s).|

### \Symfony\Component\Translation\DataCollector

#### Classes

| Class | Description |
|-------|-------------|
| [`TranslationDataCollector`](../docs/classes/Symfony/Component/Translation/DataCollector/TranslationDataCollector.md) | |

### \Symfony\Component\Translation\Dumper

#### Classes

| Class | Description |
|-------|-------------|
| [`CsvFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/CsvFileDumper.md) | CsvFileDumper generates a csv formatted string representation of a message catalogue.|
| [`FileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/FileDumper.md) | FileDumper is an implementation of DumperInterface that dump a message catalogue to file(s).|
| [`IcuResFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/IcuResFileDumper.md) | IcuResDumper generates an ICU ResourceBundle formatted string representation of a message catalogue.|
| [`IniFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/IniFileDumper.md) | IniFileDumper generates an ini formatted string representation of a message catalogue.|
| [`JsonFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/JsonFileDumper.md) | JsonFileDumper generates an json formatted string representation of a message catalogue.|
| [`MoFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/MoFileDumper.md) | MoFileDumper generates a gettext formatted string representation of a message catalogue.|
| [`PhpFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/PhpFileDumper.md) | PhpFileDumper generates PHP files from a message catalogue.|
| [`PoFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/PoFileDumper.md) | PoFileDumper generates a gettext formatted string representation of a message catalogue.|
| [`QtFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/QtFileDumper.md) | QtFileDumper generates ts files from a message catalogue.|
| [`XliffFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/XliffFileDumper.md) | XliffFileDumper generates xliff files from a message catalogue.|
| [`YamlFileDumper`](../docs/classes/Symfony/Component/Translation/Dumper/YamlFileDumper.md) | YamlFileDumper generates yaml files from a message catalogue.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`DumperInterface`](../docs/classes/Symfony/Component/Translation/Dumper/DumperInterface.md) | DumperInterface is the interface implemented by all translation dumpers.|

### \Symfony\Component\Translation\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`InvalidResourceException`](../docs/classes/Symfony/Component/Translation/Exception/InvalidResourceException.md) | Thrown when a resource cannot be loaded.|
| [`NotFoundResourceException`](../docs/classes/Symfony/Component/Translation/Exception/NotFoundResourceException.md) | Thrown when a resource does not exist.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Symfony/Component/Translation/Exception/ExceptionInterface.md) | Exception interface for all exceptions thrown by the component.|

### \Symfony\Component\Translation\Extractor

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractFileExtractor`](../docs/classes/Symfony/Component/Translation/Extractor/AbstractFileExtractor.md) | Base class used by classes that extract translation messages from files.|
| [`ChainExtractor`](../docs/classes/Symfony/Component/Translation/Extractor/ChainExtractor.md) | ChainExtractor extracts translation messages from template files.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExtractorInterface`](../docs/classes/Symfony/Component/Translation/Extractor/ExtractorInterface.md) | Extracts translation messages from a directory or files to the catalogue.|

### \Symfony\Component\Translation\Loader

#### Classes

| Class | Description |
|-------|-------------|
| [`ArrayLoader`](../docs/classes/Symfony/Component/Translation/Loader/ArrayLoader.md) | ArrayLoader loads translations from a PHP array.|
| [`CsvFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/CsvFileLoader.md) | CsvFileLoader loads translations from CSV files.|
| [`FileLoader`](../docs/classes/Symfony/Component/Translation/Loader/FileLoader.md) | ArrayLoader loads translations from a PHP array.|
| [`IcuDatFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/IcuDatFileLoader.md) | IcuResFileLoader loads translations from a resource bundle.|
| [`IcuResFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/IcuResFileLoader.md) | IcuResFileLoader loads translations from a resource bundle.|
| [`IniFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/IniFileLoader.md) | IniFileLoader loads translations from an ini file.|
| [`JsonFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/JsonFileLoader.md) | JsonFileLoader loads translations from an json file.|
| [`MoFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/MoFileLoader.md) | ArrayLoader loads translations from a PHP array.|
| [`PhpFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/PhpFileLoader.md) | PhpFileLoader loads translations from PHP files returning an array of translations.|
| [`PoFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/PoFileLoader.md) | ArrayLoader loads translations from a PHP array.|
| [`QtFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/QtFileLoader.md) | QtFileLoader loads translations from QT Translations XML files.|
| [`XliffFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/XliffFileLoader.md) | XliffFileLoader loads translations from XLIFF files.|
| [`YamlFileLoader`](../docs/classes/Symfony/Component/Translation/Loader/YamlFileLoader.md) | YamlFileLoader loads translations from Yaml files.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`LoaderInterface`](../docs/classes/Symfony/Component/Translation/Loader/LoaderInterface.md) | LoaderInterface is the interface implemented by all translation loaders.|

### \Symfony\Component\Translation\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`DataCollectorTranslatorTest`](../docs/classes/Symfony/Component/Translation/Tests/DataCollectorTranslatorTest.md) | |
| [`IdentityTranslatorTest`](../docs/classes/Symfony/Component/Translation/Tests/IdentityTranslatorTest.md) | |
| [`IntervalTest`](../docs/classes/Symfony/Component/Translation/Tests/IntervalTest.md) | |
| [`LoggingTranslatorTest`](../docs/classes/Symfony/Component/Translation/Tests/LoggingTranslatorTest.md) | |
| [`MessageCatalogueTest`](../docs/classes/Symfony/Component/Translation/Tests/MessageCatalogueTest.md) | |
| [`MessageSelectorTest`](../docs/classes/Symfony/Component/Translation/Tests/MessageSelectorTest.md) | |
| [`PluralizationRulesTest`](../docs/classes/Symfony/Component/Translation/Tests/PluralizationRulesTest.md) | Test should cover all languages mentioned on http://translate.sourceforge.net/wiki/l10n/pluralforms<br />and Plural forms mentioned on http://www.gnu.org/software/gettext/manual/gettext.html#Plural-forms.|
| [`StaleResource`](../docs/classes/Symfony/Component/Translation/Tests/StaleResource.md) | |
| [`StringClass`](../docs/classes/Symfony/Component/Translation/Tests/StringClass.md) | |
| [`TranslatorCacheTest`](../docs/classes/Symfony/Component/Translation/Tests/TranslatorCacheTest.md) | |
| [`TranslatorTest`](../docs/classes/Symfony/Component/Translation/Tests/TranslatorTest.md) | |

### \Symfony\Component\Translation\Tests\Catalogue

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractOperationTest`](../docs/classes/Symfony/Component/Translation/Tests/Catalogue/AbstractOperationTest.md) | |
| [`MergeOperationTest`](../docs/classes/Symfony/Component/Translation/Tests/Catalogue/MergeOperationTest.md) | |
| [`TargetOperationTest`](../docs/classes/Symfony/Component/Translation/Tests/Catalogue/TargetOperationTest.md) | |

### \Symfony\Component\Translation\Tests\DataCollector

#### Classes

| Class | Description |
|-------|-------------|
| [`TranslationDataCollectorTest`](../docs/classes/Symfony/Component/Translation/Tests/DataCollector/TranslationDataCollectorTest.md) | |

### \Symfony\Component\Translation\Tests\Dumper

#### Classes

| Class | Description |
|-------|-------------|
| [`ConcreteFileDumper`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/ConcreteFileDumper.md) | FileDumper is an implementation of DumperInterface that dump a message catalogue to file(s).|
| [`CsvFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/CsvFileDumperTest.md) | |
| [`FileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/FileDumperTest.md) | |
| [`IcuResFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/IcuResFileDumperTest.md) | |
| [`IniFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/IniFileDumperTest.md) | |
| [`JsonFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/JsonFileDumperTest.md) | |
| [`MoFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/MoFileDumperTest.md) | |
| [`PhpFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/PhpFileDumperTest.md) | |
| [`PoFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/PoFileDumperTest.md) | |
| [`QtFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/QtFileDumperTest.md) | |
| [`XliffFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/XliffFileDumperTest.md) | |
| [`YamlFileDumperTest`](../docs/classes/Symfony/Component/Translation/Tests/Dumper/YamlFileDumperTest.md) | |

### \Symfony\Component\Translation\Tests\Loader

#### Classes

| Class | Description |
|-------|-------------|
| [`CsvFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/CsvFileLoaderTest.md) | |
| [`IcuDatFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/IcuDatFileLoaderTest.md) | |
| [`IcuResFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/IcuResFileLoaderTest.md) | |
| [`IniFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/IniFileLoaderTest.md) | |
| [`JsonFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/JsonFileLoaderTest.md) | |
| [`LocalizedTestCase`](../docs/classes/Symfony/Component/Translation/Tests/Loader/LocalizedTestCase.md) | |
| [`MoFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/MoFileLoaderTest.md) | |
| [`PhpFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/PhpFileLoaderTest.md) | |
| [`PoFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/PoFileLoaderTest.md) | |
| [`QtFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/QtFileLoaderTest.md) | |
| [`XliffFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/XliffFileLoaderTest.md) | |
| [`YamlFileLoaderTest`](../docs/classes/Symfony/Component/Translation/Tests/Loader/YamlFileLoaderTest.md) | |

### \Symfony\Component\Translation\Tests\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`ArrayConverterTest`](../docs/classes/Symfony/Component/Translation/Tests/Util/ArrayConverterTest.md) | |

### \Symfony\Component\Translation\Tests\Writer

#### Classes

| Class | Description |
|-------|-------------|
| [`BackupDumper`](../docs/classes/Symfony/Component/Translation/Tests/Writer/BackupDumper.md) | |
| [`NonBackupDumper`](../docs/classes/Symfony/Component/Translation/Tests/Writer/NonBackupDumper.md) | |
| [`TranslationWriterTest`](../docs/classes/Symfony/Component/Translation/Tests/Writer/TranslationWriterTest.md) | |

### \Symfony\Component\Translation\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`ArrayConverter`](../docs/classes/Symfony/Component/Translation/Util/ArrayConverter.md) | ArrayConverter generates tree like structure from a message catalogue.|

### \Symfony\Component\Translation\Writer

#### Classes

| Class | Description |
|-------|-------------|
| [`TranslationWriter`](../docs/classes/Symfony/Component/Translation/Writer/TranslationWriter.md) | TranslationWriter writes translation messages.|

### \Symfony\Component\Validator

#### Classes

| Class | Description |
|-------|-------------|
| [`Constraint`](../docs/classes/Symfony/Component/Validator/Constraint.md) | Contains the properties of a constraint definition.|
| [`ConstraintValidator`](../docs/classes/Symfony/Component/Validator/ConstraintValidator.md) | Base class for constraint validators.|
| [`ConstraintValidatorFactory`](../docs/classes/Symfony/Component/Validator/ConstraintValidatorFactory.md) | Default implementation of the ConstraintValidatorFactoryInterface.|
| [`ConstraintViolation`](../docs/classes/Symfony/Component/Validator/ConstraintViolation.md) | Default implementation of {@ConstraintViolationInterface}.|
| [`ConstraintViolationList`](../docs/classes/Symfony/Component/Validator/ConstraintViolationList.md) | Default implementation of {@ConstraintViolationListInterface}.|
| [`DefaultTranslator`](../docs/classes/Symfony/Component/Validator/DefaultTranslator.md) | Simple translator implementation that simply replaces the parameters in<br />the message IDs.|
| [`ExecutionContext`](../docs/classes/Symfony/Component/Validator/ExecutionContext.md) | Default implementation of {@link ExecutionContextInterface}.|
| [`Validation`](../docs/classes/Symfony/Component/Validator/Validation.md) | Entry point for the Validator component.|
| [`ValidationVisitor`](../docs/classes/Symfony/Component/Validator/ValidationVisitor.md) | Default implementation of {@link ValidationVisitorInterface} and<br />{@link GlobalExecutionContextInterface}.|
| [`Validator`](../docs/classes/Symfony/Component/Validator/Validator.md) | Default implementation of {@link ValidatorInterface}.|
| [`ValidatorBuilder`](../docs/classes/Symfony/Component/Validator/ValidatorBuilder.md) | The default implementation of {@link ValidatorBuilderInterface}.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ClassBasedInterface`](../docs/classes/Symfony/Component/Validator/ClassBasedInterface.md) | An object backed by a PHP class.|
| [`ConstraintValidatorFactoryInterface`](../docs/classes/Symfony/Component/Validator/ConstraintValidatorFactoryInterface.md) | Specifies an object able to return the correct ConstraintValidatorInterface<br />instance given a Constraint object.|
| [`ConstraintValidatorInterface`](../docs/classes/Symfony/Component/Validator/ConstraintValidatorInterface.md) | |
| [`ConstraintViolationInterface`](../docs/classes/Symfony/Component/Validator/ConstraintViolationInterface.md) | A violation of a constraint that happened during validation.|
| [`ConstraintViolationListInterface`](../docs/classes/Symfony/Component/Validator/ConstraintViolationListInterface.md) | A list of constraint violations.|
| [`ExecutionContextInterface`](../docs/classes/Symfony/Component/Validator/ExecutionContextInterface.md) | Stores the validator&#039;s state during validation.|
| [`GlobalExecutionContextInterface`](../docs/classes/Symfony/Component/Validator/GlobalExecutionContextInterface.md) | Stores the node-independent state of a validation run.|
| [`GroupSequenceProviderInterface`](../docs/classes/Symfony/Component/Validator/GroupSequenceProviderInterface.md) | Defines the interface for a group sequence provider.|
| [`MetadataFactoryInterface`](../docs/classes/Symfony/Component/Validator/MetadataFactoryInterface.md) | Returns {@link MetadataInterface} instances for values.|
| [`MetadataInterface`](../docs/classes/Symfony/Component/Validator/MetadataInterface.md) | A container for validation metadata.|
| [`ObjectInitializerInterface`](../docs/classes/Symfony/Component/Validator/ObjectInitializerInterface.md) | Prepares an object for validation.|
| [`PropertyMetadataContainerInterface`](../docs/classes/Symfony/Component/Validator/PropertyMetadataContainerInterface.md) | A container for {@link PropertyMetadataInterface} instances.|
| [`PropertyMetadataInterface`](../docs/classes/Symfony/Component/Validator/PropertyMetadataInterface.md) | A container for validation metadata of a property.|
| [`ValidationVisitorInterface`](../docs/classes/Symfony/Component/Validator/ValidationVisitorInterface.md) | Validates values against constraints defined in {@link MetadataInterface}<br />instances.|
| [`ValidatorBuilderInterface`](../docs/classes/Symfony/Component/Validator/ValidatorBuilderInterface.md) | A configurable builder for ValidatorInterface objects.|
| [`ValidatorInterface`](../docs/classes/Symfony/Component/Validator/ValidatorInterface.md) | Validates values and graphs of objects and arrays.|

### \Symfony\Component\Validator\Constraints

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractComparison`](../docs/classes/Symfony/Component/Validator/Constraints/AbstractComparison.md) | Used for the comparison of values.|
| [`AbstractComparisonValidator`](../docs/classes/Symfony/Component/Validator/Constraints/AbstractComparisonValidator.md) | Provides a base class for the validation of property comparisons.|
| [`All`](../docs/classes/Symfony/Component/Validator/Constraints/All.md) | A constraint that is composed of other constraints.|
| [`AllValidator`](../docs/classes/Symfony/Component/Validator/Constraints/AllValidator.md) | Base class for constraint validators.|
| [`Bic`](../docs/classes/Symfony/Component/Validator/Constraints/Bic.md) | Contains the properties of a constraint definition.|
| [`BicValidator`](../docs/classes/Symfony/Component/Validator/Constraints/BicValidator.md) | Base class for constraint validators.|
| [`Blank`](../docs/classes/Symfony/Component/Validator/Constraints/Blank.md) | Contains the properties of a constraint definition.|
| [`BlankValidator`](../docs/classes/Symfony/Component/Validator/Constraints/BlankValidator.md) | Base class for constraint validators.|
| [`Callback`](../docs/classes/Symfony/Component/Validator/Constraints/Callback.md) | Contains the properties of a constraint definition.|
| [`CallbackValidator`](../docs/classes/Symfony/Component/Validator/Constraints/CallbackValidator.md) | Validator for Callback constraint.|
| [`CardScheme`](../docs/classes/Symfony/Component/Validator/Constraints/CardScheme.md) | Metadata for the CardSchemeValidator.|
| [`CardSchemeValidator`](../docs/classes/Symfony/Component/Validator/Constraints/CardSchemeValidator.md) | Validates that a card number belongs to a specified scheme.|
| [`Choice`](../docs/classes/Symfony/Component/Validator/Constraints/Choice.md) | Contains the properties of a constraint definition.|
| [`ChoiceValidator`](../docs/classes/Symfony/Component/Validator/Constraints/ChoiceValidator.md) | ChoiceValidator validates that the value is one of the expected values.|
| [`Collection`](../docs/classes/Symfony/Component/Validator/Constraints/Collection.md) | A constraint that is composed of other constraints.|
| [`CollectionValidator`](../docs/classes/Symfony/Component/Validator/Constraints/CollectionValidator.md) | Base class for constraint validators.|
| [`Composite`](../docs/classes/Symfony/Component/Validator/Constraints/Composite.md) | A constraint that is composed of other constraints.|
| [`Count`](../docs/classes/Symfony/Component/Validator/Constraints/Count.md) | Contains the properties of a constraint definition.|
| [`CountValidator`](../docs/classes/Symfony/Component/Validator/Constraints/CountValidator.md) | Base class for constraint validators.|
| [`Country`](../docs/classes/Symfony/Component/Validator/Constraints/Country.md) | Contains the properties of a constraint definition.|
| [`CountryValidator`](../docs/classes/Symfony/Component/Validator/Constraints/CountryValidator.md) | Validates whether a value is a valid country code.|
| [`Currency`](../docs/classes/Symfony/Component/Validator/Constraints/Currency.md) | Contains the properties of a constraint definition.|
| [`CurrencyValidator`](../docs/classes/Symfony/Component/Validator/Constraints/CurrencyValidator.md) | Validates whether a value is a valid currency.|
| [`Date`](../docs/classes/Symfony/Component/Validator/Constraints/Date.md) | Contains the properties of a constraint definition.|
| [`DateTime`](../docs/classes/Symfony/Component/Validator/Constraints/DateTime.md) | Contains the properties of a constraint definition.|
| [`DateTimeValidator`](../docs/classes/Symfony/Component/Validator/Constraints/DateTimeValidator.md) | Base class for constraint validators.|
| [`DateValidator`](../docs/classes/Symfony/Component/Validator/Constraints/DateValidator.md) | Base class for constraint validators.|
| [`Email`](../docs/classes/Symfony/Component/Validator/Constraints/Email.md) | Contains the properties of a constraint definition.|
| [`EmailValidator`](../docs/classes/Symfony/Component/Validator/Constraints/EmailValidator.md) | Base class for constraint validators.|
| [`EqualTo`](../docs/classes/Symfony/Component/Validator/Constraints/EqualTo.md) | Used for the comparison of values.|
| [`EqualToValidator`](../docs/classes/Symfony/Component/Validator/Constraints/EqualToValidator.md) | Validates values are equal (==).|
| [`Existence`](../docs/classes/Symfony/Component/Validator/Constraints/Existence.md) | A constraint that is composed of other constraints.|
| [`Expression`](../docs/classes/Symfony/Component/Validator/Constraints/Expression.md) | Contains the properties of a constraint definition.|
| [`ExpressionValidator`](../docs/classes/Symfony/Component/Validator/Constraints/ExpressionValidator.md) | Base class for constraint validators.|
| [`False`](../docs/classes/Symfony/Component/Validator/Constraints/False.md) | Contains the properties of a constraint definition.|
| [`FalseValidator`](../docs/classes/Symfony/Component/Validator/Constraints/FalseValidator.md) | Base class for constraint validators.|
| [`File`](../docs/classes/Symfony/Component/Validator/Constraints/File.md) | Contains the properties of a constraint definition.|
| [`FileValidator`](../docs/classes/Symfony/Component/Validator/Constraints/FileValidator.md) | Base class for constraint validators.|
| [`GreaterThan`](../docs/classes/Symfony/Component/Validator/Constraints/GreaterThan.md) | Used for the comparison of values.|
| [`GreaterThanOrEqual`](../docs/classes/Symfony/Component/Validator/Constraints/GreaterThanOrEqual.md) | Used for the comparison of values.|
| [`GreaterThanOrEqualValidator`](../docs/classes/Symfony/Component/Validator/Constraints/GreaterThanOrEqualValidator.md) | Validates values are greater than or equal to the previous (&gt;=).|
| [`GreaterThanValidator`](../docs/classes/Symfony/Component/Validator/Constraints/GreaterThanValidator.md) | Validates values are greater than the previous (&gt;).|
| [`GroupSequence`](../docs/classes/Symfony/Component/Validator/Constraints/GroupSequence.md) | A sequence of validation groups.|
| [`GroupSequenceProvider`](../docs/classes/Symfony/Component/Validator/Constraints/GroupSequenceProvider.md) | Annotation to define a group sequence provider.|
| [`IbanValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IbanValidator.md) | Base class for constraint validators.|
| [`IdenticalTo`](../docs/classes/Symfony/Component/Validator/Constraints/IdenticalTo.md) | Used for the comparison of values.|
| [`IdenticalToValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IdenticalToValidator.md) | Validates values are identical (===).|
| [`Image`](../docs/classes/Symfony/Component/Validator/Constraints/Image.md) | Contains the properties of a constraint definition.|
| [`ImageValidator`](../docs/classes/Symfony/Component/Validator/Constraints/ImageValidator.md) | Validates whether a value is a valid image file and is valid<br />against minWidth, maxWidth, minHeight and maxHeight constraints.|
| [`Ip`](../docs/classes/Symfony/Component/Validator/Constraints/Ip.md) | Validates that a value is a valid IP address.|
| [`IpValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IpValidator.md) | Validates whether a value is a valid IP address.|
| [`IsFalse`](../docs/classes/Symfony/Component/Validator/Constraints/IsFalse.md) | Contains the properties of a constraint definition.|
| [`IsFalseValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IsFalseValidator.md) | Base class for constraint validators.|
| [`IsNull`](../docs/classes/Symfony/Component/Validator/Constraints/IsNull.md) | Contains the properties of a constraint definition.|
| [`IsNullValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IsNullValidator.md) | Base class for constraint validators.|
| [`IsTrue`](../docs/classes/Symfony/Component/Validator/Constraints/IsTrue.md) | Contains the properties of a constraint definition.|
| [`IsTrueValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IsTrueValidator.md) | Base class for constraint validators.|
| [`Isbn`](../docs/classes/Symfony/Component/Validator/Constraints/Isbn.md) | Contains the properties of a constraint definition.|
| [`IsbnValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IsbnValidator.md) | Validates whether the value is a valid ISBN-10 or ISBN-13.|
| [`Issn`](../docs/classes/Symfony/Component/Validator/Constraints/Issn.md) | Contains the properties of a constraint definition.|
| [`IssnValidator`](../docs/classes/Symfony/Component/Validator/Constraints/IssnValidator.md) | Validates whether the value is a valid ISSN.|
| [`Language`](../docs/classes/Symfony/Component/Validator/Constraints/Language.md) | Contains the properties of a constraint definition.|
| [`LanguageValidator`](../docs/classes/Symfony/Component/Validator/Constraints/LanguageValidator.md) | Validates whether a value is a valid language code.|
| [`Length`](../docs/classes/Symfony/Component/Validator/Constraints/Length.md) | Contains the properties of a constraint definition.|
| [`LengthValidator`](../docs/classes/Symfony/Component/Validator/Constraints/LengthValidator.md) | Base class for constraint validators.|
| [`LessThan`](../docs/classes/Symfony/Component/Validator/Constraints/LessThan.md) | Used for the comparison of values.|
| [`LessThanOrEqual`](../docs/classes/Symfony/Component/Validator/Constraints/LessThanOrEqual.md) | Used for the comparison of values.|
| [`LessThanOrEqualValidator`](../docs/classes/Symfony/Component/Validator/Constraints/LessThanOrEqualValidator.md) | Validates values are less than or equal to the previous (&lt;=).|
| [`LessThanValidator`](../docs/classes/Symfony/Component/Validator/Constraints/LessThanValidator.md) | Validates values are less than the previous (&lt;).|
| [`Locale`](../docs/classes/Symfony/Component/Validator/Constraints/Locale.md) | Contains the properties of a constraint definition.|
| [`LocaleValidator`](../docs/classes/Symfony/Component/Validator/Constraints/LocaleValidator.md) | Validates whether a value is a valid locale code.|
| [`Luhn`](../docs/classes/Symfony/Component/Validator/Constraints/Luhn.md) | Metadata for the LuhnValidator.|
| [`LuhnValidator`](../docs/classes/Symfony/Component/Validator/Constraints/LuhnValidator.md) | Validates a PAN using the LUHN Algorithm.|
| [`NotBlank`](../docs/classes/Symfony/Component/Validator/Constraints/NotBlank.md) | Contains the properties of a constraint definition.|
| [`NotBlankValidator`](../docs/classes/Symfony/Component/Validator/Constraints/NotBlankValidator.md) | Base class for constraint validators.|
| [`NotEqualTo`](../docs/classes/Symfony/Component/Validator/Constraints/NotEqualTo.md) | Used for the comparison of values.|
| [`NotEqualToValidator`](../docs/classes/Symfony/Component/Validator/Constraints/NotEqualToValidator.md) | Validates values are all unequal (!=).|
| [`NotIdenticalTo`](../docs/classes/Symfony/Component/Validator/Constraints/NotIdenticalTo.md) | Used for the comparison of values.|
| [`NotIdenticalToValidator`](../docs/classes/Symfony/Component/Validator/Constraints/NotIdenticalToValidator.md) | Validates values aren&#039;t identical (!==).|
| [`NotNull`](../docs/classes/Symfony/Component/Validator/Constraints/NotNull.md) | Contains the properties of a constraint definition.|
| [`NotNullValidator`](../docs/classes/Symfony/Component/Validator/Constraints/NotNullValidator.md) | Base class for constraint validators.|
| [`Null`](../docs/classes/Symfony/Component/Validator/Constraints/Null.md) | Contains the properties of a constraint definition.|
| [`NullValidator`](../docs/classes/Symfony/Component/Validator/Constraints/NullValidator.md) | Base class for constraint validators.|
| [`Optional`](../docs/classes/Symfony/Component/Validator/Constraints/Optional.md) | A constraint that is composed of other constraints.|
| [`Range`](../docs/classes/Symfony/Component/Validator/Constraints/Range.md) | Contains the properties of a constraint definition.|
| [`RangeValidator`](../docs/classes/Symfony/Component/Validator/Constraints/RangeValidator.md) | Base class for constraint validators.|
| [`Regex`](../docs/classes/Symfony/Component/Validator/Constraints/Regex.md) | Contains the properties of a constraint definition.|
| [`RegexValidator`](../docs/classes/Symfony/Component/Validator/Constraints/RegexValidator.md) | Validates whether a value match or not given regexp pattern.|
| [`Required`](../docs/classes/Symfony/Component/Validator/Constraints/Required.md) | A constraint that is composed of other constraints.|
| [`Time`](../docs/classes/Symfony/Component/Validator/Constraints/Time.md) | Contains the properties of a constraint definition.|
| [`TimeValidator`](../docs/classes/Symfony/Component/Validator/Constraints/TimeValidator.md) | Base class for constraint validators.|
| [`Traverse`](../docs/classes/Symfony/Component/Validator/Constraints/Traverse.md) | Contains the properties of a constraint definition.|
| [`True`](../docs/classes/Symfony/Component/Validator/Constraints/True.md) | Contains the properties of a constraint definition.|
| [`TrueValidator`](../docs/classes/Symfony/Component/Validator/Constraints/TrueValidator.md) | Base class for constraint validators.|
| [`Type`](../docs/classes/Symfony/Component/Validator/Constraints/Type.md) | Contains the properties of a constraint definition.|
| [`TypeValidator`](../docs/classes/Symfony/Component/Validator/Constraints/TypeValidator.md) | Base class for constraint validators.|
| [`Url`](../docs/classes/Symfony/Component/Validator/Constraints/Url.md) | Contains the properties of a constraint definition.|
| [`UrlValidator`](../docs/classes/Symfony/Component/Validator/Constraints/UrlValidator.md) | Base class for constraint validators.|
| [`Uuid`](../docs/classes/Symfony/Component/Validator/Constraints/Uuid.md) | Contains the properties of a constraint definition.|
| [`UuidValidator`](../docs/classes/Symfony/Component/Validator/Constraints/UuidValidator.md) | Validates whether the value is a valid UUID (also known as GUID).|
| [`Valid`](../docs/classes/Symfony/Component/Validator/Constraints/Valid.md) | Contains the properties of a constraint definition.|

### \Symfony\Component\Validator\Constraints\Collection

#### Classes

| Class | Description |
|-------|-------------|
| [`Optional`](../docs/classes/Symfony/Component/Validator/Constraints/Collection/Optional.md) | A constraint that is composed of other constraints.|
| [`Required`](../docs/classes/Symfony/Component/Validator/Constraints/Collection/Required.md) | A constraint that is composed of other constraints.|

### \Symfony\Component\Validator\Context

#### Classes

| Class | Description |
|-------|-------------|
| [`LegacyExecutionContext`](../docs/classes/Symfony/Component/Validator/Context/LegacyExecutionContext.md) | An execution context that is compatible with the legacy API (&lt; 2.5).|
| [`LegacyExecutionContextFactory`](../docs/classes/Symfony/Component/Validator/Context/LegacyExecutionContextFactory.md) | Creates new {@link LegacyExecutionContext} instances.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExecutionContextFactoryInterface`](../docs/classes/Symfony/Component/Validator/Context/ExecutionContextFactoryInterface.md) | Creates instances of {@link ExecutionContextInterface}.|
| [`ExecutionContextInterface`](../docs/classes/Symfony/Component/Validator/Context/ExecutionContextInterface.md) | The context of a validation run.|

### \Symfony\Component\Validator\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`BadMethodCallException`](../docs/classes/Symfony/Component/Validator/Exception/BadMethodCallException.md) | Base BadMethodCallException for the Validator component.|
| [`ConstraintDefinitionException`](../docs/classes/Symfony/Component/Validator/Exception/ConstraintDefinitionException.md) | Base RuntimeException for the Validator component.|
| [`GroupDefinitionException`](../docs/classes/Symfony/Component/Validator/Exception/GroupDefinitionException.md) | Base RuntimeException for the Validator component.|
| [`InvalidArgumentException`](../docs/classes/Symfony/Component/Validator/Exception/InvalidArgumentException.md) | Base InvalidArgumentException for the Validator component.|
| [`InvalidOptionsException`](../docs/classes/Symfony/Component/Validator/Exception/InvalidOptionsException.md) | Base RuntimeException for the Validator component.|
| [`MappingException`](../docs/classes/Symfony/Component/Validator/Exception/MappingException.md) | Base RuntimeException for the Validator component.|
| [`MissingOptionsException`](../docs/classes/Symfony/Component/Validator/Exception/MissingOptionsException.md) | Base RuntimeException for the Validator component.|
| [`NoSuchMetadataException`](../docs/classes/Symfony/Component/Validator/Exception/NoSuchMetadataException.md) | Base RuntimeException for the Validator component.|
| [`OutOfBoundsException`](../docs/classes/Symfony/Component/Validator/Exception/OutOfBoundsException.md) | Base OutOfBoundsException for the Validator component.|
| [`RuntimeException`](../docs/classes/Symfony/Component/Validator/Exception/RuntimeException.md) | Base RuntimeException for the Validator component.|
| [`UnexpectedTypeException`](../docs/classes/Symfony/Component/Validator/Exception/UnexpectedTypeException.md) | Base RuntimeException for the Validator component.|
| [`UnsupportedMetadataException`](../docs/classes/Symfony/Component/Validator/Exception/UnsupportedMetadataException.md) | Base InvalidArgumentException for the Validator component.|
| [`ValidatorException`](../docs/classes/Symfony/Component/Validator/Exception/ValidatorException.md) | Base RuntimeException for the Validator component.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Symfony/Component/Validator/Exception/ExceptionInterface.md) | Base ExceptionInterface for the Validator component.|

### \Symfony\Component\Validator\Mapping

#### Classes

| Class | Description |
|-------|-------------|
| [`BlackholeMetadataFactory`](../docs/classes/Symfony/Component/Validator/Mapping/BlackholeMetadataFactory.md) | Alias of {@link Factory\BlackHoleMetadataFactory}.|
| [`CascadingStrategy`](../docs/classes/Symfony/Component/Validator/Mapping/CascadingStrategy.md) | Specifies whether an object should be cascaded.|
| [`ClassMetadata`](../docs/classes/Symfony/Component/Validator/Mapping/ClassMetadata.md) | Default implementation of {@link ClassMetadataInterface}.|
| [`ClassMetadataFactory`](../docs/classes/Symfony/Component/Validator/Mapping/ClassMetadataFactory.md) | Alias of {@link LazyLoadingMetadataFactory}.|
| [`ElementMetadata`](../docs/classes/Symfony/Component/Validator/Mapping/ElementMetadata.md) | Contains the metadata of a structural element.|
| [`GenericMetadata`](../docs/classes/Symfony/Component/Validator/Mapping/GenericMetadata.md) | A generic container of {@link Constraint} objects.|
| [`GetterMetadata`](../docs/classes/Symfony/Component/Validator/Mapping/GetterMetadata.md) | Stores all metadata needed for validating a class property via its getter<br />method.|
| [`MemberMetadata`](../docs/classes/Symfony/Component/Validator/Mapping/MemberMetadata.md) | Stores all metadata needed for validating a class property.|
| [`PropertyMetadata`](../docs/classes/Symfony/Component/Validator/Mapping/PropertyMetadata.md) | Stores all metadata needed for validating a class property.|
| [`TraversalStrategy`](../docs/classes/Symfony/Component/Validator/Mapping/TraversalStrategy.md) | Specifies whether and how a traversable object should be traversed.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ClassMetadataInterface`](../docs/classes/Symfony/Component/Validator/Mapping/ClassMetadataInterface.md) | Stores all metadata needed for validating objects of specific class.|
| [`MetadataInterface`](../docs/classes/Symfony/Component/Validator/Mapping/MetadataInterface.md) | A container for validation metadata.|
| [`PropertyMetadataInterface`](../docs/classes/Symfony/Component/Validator/Mapping/PropertyMetadataInterface.md) | Stores all metadata needed for validating the value of a class property.|

### \Symfony\Component\Validator\Mapping\Cache

#### Classes

| Class | Description |
|-------|-------------|
| [`ApcCache`](../docs/classes/Symfony/Component/Validator/Mapping/Cache/ApcCache.md) | |
| [`DoctrineCache`](../docs/classes/Symfony/Component/Validator/Mapping/Cache/DoctrineCache.md) | Adapts a Doctrine cache to a CacheInterface.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`CacheInterface`](../docs/classes/Symfony/Component/Validator/Mapping/Cache/CacheInterface.md) | Persists ClassMetadata instances in a cache.|

### \Symfony\Component\Validator\Mapping\Factory

#### Classes

| Class | Description |
|-------|-------------|
| [`BlackHoleMetadataFactory`](../docs/classes/Symfony/Component/Validator/Mapping/Factory/BlackHoleMetadataFactory.md) | Metadata factory that does not store metadata.|
| [`LazyLoadingMetadataFactory`](../docs/classes/Symfony/Component/Validator/Mapping/Factory/LazyLoadingMetadataFactory.md) | Creates new {@link ClassMetadataInterface} instances.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`MetadataFactoryInterface`](../docs/classes/Symfony/Component/Validator/Mapping/Factory/MetadataFactoryInterface.md) | Returns {@link \Symfony\Component\Validator\Mapping\MetadataInterface} instances for values.|

### \Symfony\Component\Validator\Mapping\Loader

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/AbstractLoader.md) | Base loader for validation metadata.|
| [`AnnotationLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/AnnotationLoader.md) | Loads validation metadata using a Doctrine annotation {@link Reader}.|
| [`FileLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/FileLoader.md) | Base loader for loading validation metadata from a file.|
| [`FilesLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/FilesLoader.md) | Base loader for loading validation metadata from a list of files.|
| [`LoaderChain`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/LoaderChain.md) | Loads validation metadata from multiple {@link LoaderInterface} instances.|
| [`StaticMethodLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/StaticMethodLoader.md) | Loads validation metadata by calling a static method on the loaded class.|
| [`XmlFileLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/XmlFileLoader.md) | Loads validation metadata from an XML file.|
| [`XmlFilesLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/XmlFilesLoader.md) | Loads validation metadata from a list of XML files.|
| [`YamlFileLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/YamlFileLoader.md) | Loads validation metadata from a YAML file.|
| [`YamlFilesLoader`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/YamlFilesLoader.md) | Loads validation metadata from a list of YAML files.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`LoaderInterface`](../docs/classes/Symfony/Component/Validator/Mapping/Loader/LoaderInterface.md) | Loads validation metadata into {@link ClassMetadata} instances.|

### \Symfony\Component\Validator\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`ConstraintTest`](../docs/classes/Symfony/Component/Validator/Tests/ConstraintTest.md) | |
| [`ConstraintViolationListTest`](../docs/classes/Symfony/Component/Validator/Tests/ConstraintViolationListTest.md) | |
| [`ConstraintViolationTest`](../docs/classes/Symfony/Component/Validator/Tests/ConstraintViolationTest.md) | |
| [`ExecutionContextTest_TestClass`](../docs/classes/Symfony/Component/Validator/Tests/ExecutionContextTest_TestClass.md) | |
| [`LegacyExecutionContextTest`](../docs/classes/Symfony/Component/Validator/Tests/LegacyExecutionContextTest.md) | |
| [`LegacyValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/LegacyValidatorTest.md) | Verifies that a validator satisfies the API of Symfony &lt; 2.5.|
| [`ValidatorBuilderTest`](../docs/classes/Symfony/Component/Validator/Tests/ValidatorBuilderTest.md) | |

### \Symfony\Component\Validator\Tests\Constraints

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractComparisonValidatorTestCase`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/AbstractComparisonValidatorTestCase.md) | |
| [`AbstractConstraintValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/AbstractConstraintValidatorTest.md) | |
| [`AllTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/AllTest.md) | |
| [`AllValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/AllValidatorTest.md) | |
| [`BicValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/BicValidatorTest.md) | |
| [`BlankValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/BlankValidatorTest.md) | |
| [`CallbackValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CallbackValidatorTest.md) | |
| [`CallbackValidatorTest_Class`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CallbackValidatorTest_Class.md) | |
| [`CallbackValidatorTest_Object`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CallbackValidatorTest_Object.md) | |
| [`CardSchemeValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CardSchemeValidatorTest.md) | |
| [`ChoiceValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/ChoiceValidatorTest.md) | |
| [`CollectionTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CollectionTest.md) | |
| [`CollectionValidatorArrayObjectTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CollectionValidatorArrayObjectTest.md) | |
| [`CollectionValidatorArrayTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CollectionValidatorArrayTest.md) | |
| [`CollectionValidatorCustomArrayObjectTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CollectionValidatorCustomArrayObjectTest.md) | |
| [`CollectionValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CollectionValidatorTest.md) | |
| [`ComparisonTest_Class`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/ComparisonTest_Class.md) | |
| [`CompositeTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CompositeTest.md) | |
| [`ConcreteComposite`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/ConcreteComposite.md) | A constraint that is composed of other constraints.|
| [`CountValidatorArrayTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CountValidatorArrayTest.md) | |
| [`CountValidatorCountableTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CountValidatorCountableTest.md) | |
| [`CountValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CountValidatorTest.md) | |
| [`CountryValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CountryValidatorTest.md) | |
| [`CurrencyValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/CurrencyValidatorTest.md) | |
| [`DateTimeValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/DateTimeValidatorTest.md) | |
| [`DateValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/DateValidatorTest.md) | |
| [`EmailProvider`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/EmailProvider.md) | |
| [`EmailValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/EmailValidatorTest.md) | |
| [`EqualToValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/EqualToValidatorTest.md) | |
| [`ExpressionValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/ExpressionValidatorTest.md) | |
| [`FileTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/FileTest.md) | |
| [`FileValidatorObjectTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/FileValidatorObjectTest.md) | |
| [`FileValidatorPathTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/FileValidatorPathTest.md) | |
| [`FileValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/FileValidatorTest.md) | |
| [`GreaterThanOrEqualValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/GreaterThanOrEqualValidatorTest.md) | |
| [`GreaterThanValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/GreaterThanValidatorTest.md) | |
| [`GroupSequenceTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/GroupSequenceTest.md) | |
| [`IbanValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IbanValidatorTest.md) | |
| [`IdenticalToValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IdenticalToValidatorTest.md) | |
| [`ImageValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/ImageValidatorTest.md) | |
| [`IpValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IpValidatorTest.md) | |
| [`IsFalseValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IsFalseValidatorTest.md) | |
| [`IsNullValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IsNullValidatorTest.md) | |
| [`IsTrueValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IsTrueValidatorTest.md) | |
| [`IsbnValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IsbnValidatorTest.md) | |
| [`IssnValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/IssnValidatorTest.md) | |
| [`LanguageValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/LanguageValidatorTest.md) | |
| [`LengthValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/LengthValidatorTest.md) | |
| [`LessThanOrEqualValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/LessThanOrEqualValidatorTest.md) | |
| [`LessThanValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/LessThanValidatorTest.md) | |
| [`LocaleValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/LocaleValidatorTest.md) | |
| [`LuhnValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/LuhnValidatorTest.md) | |
| [`NotBlankValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/NotBlankValidatorTest.md) | |
| [`NotEqualToValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/NotEqualToValidatorTest.md) | |
| [`NotIdenticalToValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/NotIdenticalToValidatorTest.md) | |
| [`NotNullValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/NotNullValidatorTest.md) | |
| [`RangeValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/RangeValidatorTest.md) | |
| [`RegexTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/RegexTest.md) | |
| [`RegexValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/RegexValidatorTest.md) | |
| [`TimeValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/TimeValidatorTest.md) | |
| [`TypeValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/TypeValidatorTest.md) | |
| [`UrlValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/UrlValidatorTest.md) | |
| [`UuidValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/UuidValidatorTest.md) | |
| [`ValidTest`](../docs/classes/Symfony/Component/Validator/Tests/Constraints/ValidTest.md) | |

### \Symfony\Component\Validator\Tests\Fixtures

#### Classes

| Class | Description |
|-------|-------------|
| [`CallbackClass`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/CallbackClass.md) | |
| [`ClassConstraint`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ClassConstraint.md) | Contains the properties of a constraint definition.|
| [`ConstraintA`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ConstraintA.md) | Contains the properties of a constraint definition.|
| [`ConstraintAValidator`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ConstraintAValidator.md) | Base class for constraint validators.|
| [`ConstraintB`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ConstraintB.md) | Contains the properties of a constraint definition.|
| [`ConstraintC`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ConstraintC.md) | Contains the properties of a constraint definition.|
| [`ConstraintWithValue`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ConstraintWithValue.md) | Contains the properties of a constraint definition.|
| [`ConstraintWithValueAsDefault`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ConstraintWithValueAsDefault.md) | Contains the properties of a constraint definition.|
| [`Countable`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/Countable.md) | |
| [`CustomArrayObject`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/CustomArrayObject.md) | This class is a hand written simplified version of PHP native `ArrayObject`<br />class, to show that it behaves differently than the PHP native implementation.|
| [`Entity`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/Entity.md) | |
| [`EntityParent`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityParent.md) | |
| [`EntityStaticCar`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityStaticCar.md) | |
| [`EntityStaticCarTurbo`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityStaticCarTurbo.md) | |
| [`EntityStaticVehicle`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityStaticVehicle.md) | |
| [`FailingConstraint`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/FailingConstraint.md) | Contains the properties of a constraint definition.|
| [`FailingConstraintValidator`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/FailingConstraintValidator.md) | Base class for constraint validators.|
| [`FakeClassMetadata`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/FakeClassMetadata.md) | Default implementation of {@link ClassMetadataInterface}.|
| [`FakeMetadataFactory`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/FakeMetadataFactory.md) | |
| [`FilesLoader`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/FilesLoader.md) | Base loader for loading validation metadata from a list of files.|
| [`GroupSequenceProviderChildEntity`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/GroupSequenceProviderChildEntity.md) | |
| [`GroupSequenceProviderEntity`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/GroupSequenceProviderEntity.md) | |
| [`InvalidConstraint`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/InvalidConstraint.md) | Contains the properties of a constraint definition.|
| [`InvalidConstraintValidator`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/InvalidConstraintValidator.md) | |
| [`PropertyConstraint`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/PropertyConstraint.md) | Contains the properties of a constraint definition.|
| [`Reference`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/Reference.md) | |
| [`StubGlobalExecutionContext`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/StubGlobalExecutionContext.md) | |
| [`ToString`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/ToString.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`EntityInterfaceA`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityInterfaceA.md) | |
| [`EntityInterfaceB`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityInterfaceB.md) | |
| [`EntityParentInterface`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/EntityParentInterface.md) | |
| [`LegacyClassMetadata`](../docs/classes/Symfony/Component/Validator/Tests/Fixtures/LegacyClassMetadata.md) | A container for validation metadata.|

### \Symfony\Component\Validator\Tests\Mapping

#### Classes

| Class | Description |
|-------|-------------|
| [`ClassMetadataTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/ClassMetadataTest.md) | |
| [`GetterMetadataTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/GetterMetadataTest.md) | |
| [`LegacyElementMetadataTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/LegacyElementMetadataTest.md) | |
| [`MemberMetadataTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/MemberMetadataTest.md) | |
| [`PropertyMetadataTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/PropertyMetadataTest.md) | |
| [`TestElementMetadata`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/TestElementMetadata.md) | Contains the metadata of a structural element.|
| [`TestMemberMetadata`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/TestMemberMetadata.md) | Stores all metadata needed for validating a class property.|

### \Symfony\Component\Validator\Tests\Mapping\Cache

#### Classes

| Class | Description |
|-------|-------------|
| [`DoctrineCacheTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Cache/DoctrineCacheTest.md) | |
| [`LegacyApcCacheTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Cache/LegacyApcCacheTest.md) | |

### \Symfony\Component\Validator\Tests\Mapping\Factory

#### Classes

| Class | Description |
|-------|-------------|
| [`BlackHoleMetadataFactoryTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Factory/BlackHoleMetadataFactoryTest.md) | |
| [`LazyLoadingMetadataFactoryTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Factory/LazyLoadingMetadataFactoryTest.md) | |
| [`TestLoader`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Factory/TestLoader.md) | |

### \Symfony\Component\Validator\Tests\Mapping\Loader

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractStaticLoader`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/AbstractStaticLoader.md) | |
| [`AbstractStaticMethodLoader`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/AbstractStaticMethodLoader.md) | |
| [`AnnotationLoaderTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/AnnotationLoaderTest.md) | |
| [`BaseStaticLoaderDocument`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/BaseStaticLoaderDocument.md) | |
| [`FilesLoaderTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/FilesLoaderTest.md) | |
| [`LoaderChainTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/LoaderChainTest.md) | |
| [`StaticLoaderDocument`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/StaticLoaderDocument.md) | |
| [`StaticLoaderEntity`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/StaticLoaderEntity.md) | |
| [`StaticMethodLoaderTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/StaticMethodLoaderTest.md) | |
| [`XmlFileLoaderTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/XmlFileLoaderTest.md) | |
| [`YamlFileLoaderTest`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/YamlFileLoaderTest.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`StaticLoaderInterface`](../docs/classes/Symfony/Component/Validator/Tests/Mapping/Loader/StaticLoaderInterface.md) | |

### \Symfony\Component\Validator\Tests\Resources

#### Classes

| Class | Description |
|-------|-------------|
| [`TranslationFilesTest`](../docs/classes/Symfony/Component/Validator/Tests/Resources/TranslationFilesTest.md) | |

### \Symfony\Component\Validator\Tests\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`PropertyPathTest`](../docs/classes/Symfony/Component/Validator/Tests/Util/PropertyPathTest.md) | |

### \Symfony\Component\Validator\Tests\Validator

#### Classes

| Class | Description |
|-------|-------------|
| [`Abstract2Dot5ApiTest`](../docs/classes/Symfony/Component/Validator/Tests/Validator/Abstract2Dot5ApiTest.md) | Verifies that a validator satisfies the API of Symfony 2.5+.|
| [`AbstractLegacyApiTest`](../docs/classes/Symfony/Component/Validator/Tests/Validator/AbstractLegacyApiTest.md) | Verifies that a validator satisfies the API of Symfony &lt; 2.5.|
| [`AbstractValidatorTest`](../docs/classes/Symfony/Component/Validator/Tests/Validator/AbstractValidatorTest.md) | |
| [`LegacyValidator2Dot5ApiTest`](../docs/classes/Symfony/Component/Validator/Tests/Validator/LegacyValidator2Dot5ApiTest.md) | Verifies that a validator satisfies the API of Symfony 2.5+.|
| [`LegacyValidatorLegacyApiTest`](../docs/classes/Symfony/Component/Validator/Tests/Validator/LegacyValidatorLegacyApiTest.md) | Verifies that a validator satisfies the API of Symfony &lt; 2.5.|
| [`RecursiveValidator2Dot5ApiTest`](../docs/classes/Symfony/Component/Validator/Tests/Validator/RecursiveValidator2Dot5ApiTest.md) | Verifies that a validator satisfies the API of Symfony 2.5+.|

### \Symfony\Component\Validator\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`PropertyPath`](../docs/classes/Symfony/Component/Validator/Util/PropertyPath.md) | Contains utility methods for dealing with property paths.|

### \Symfony\Component\Validator\Validator

#### Classes

| Class | Description |
|-------|-------------|
| [`LegacyValidator`](../docs/classes/Symfony/Component/Validator/Validator/LegacyValidator.md) | A validator that supports both the API of Symfony &lt; 2.5 and Symfony 2.5+.|
| [`RecursiveContextualValidator`](../docs/classes/Symfony/Component/Validator/Validator/RecursiveContextualValidator.md) | Recursive implementation of {@link ContextualValidatorInterface}.|
| [`RecursiveValidator`](../docs/classes/Symfony/Component/Validator/Validator/RecursiveValidator.md) | Recursive implementation of {@link ValidatorInterface}.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ContextualValidatorInterface`](../docs/classes/Symfony/Component/Validator/Validator/ContextualValidatorInterface.md) | A validator in a specific execution context.|
| [`ValidatorInterface`](../docs/classes/Symfony/Component/Validator/Validator/ValidatorInterface.md) | Validates PHP values against constraints.|

### \Symfony\Component\Validator\Violation

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ConstraintViolationBuilderInterface`](../docs/classes/Symfony/Component/Validator/Violation/ConstraintViolationBuilderInterface.md) | Builds {@link \Symfony\Component\Validator\ConstraintViolationInterface}<br />objects.|

### \Twig

#### Classes

| Class | Description |
|-------|-------------|
| [`Compiler`](../docs/classes/Twig/Compiler.md) | Compiles a node to PHP code.|
| [`Environment`](../docs/classes/Twig/Environment.md) | Stores the Twig configuration and renders templates.|
| [`FileExtensionEscapingStrategy`](../docs/classes/Twig/FileExtensionEscapingStrategy.md) | Default autoescaping strategy based on file names.|
| [`Lexer`](../docs/classes/Twig/Lexer.md) | Lexes a template string.|
| [`Markup`](../docs/classes/Twig/Markup.md) | Marks a content as safe.|
| [`NodeTraverser`](../docs/classes/Twig/NodeTraverser.md) | A node traverser.|
| [`Parser`](../docs/classes/Twig/Parser.md) | Default parser implementation.|
| [`Source`](../docs/classes/Twig/Source.md) | Holds information about a non-compiled Twig template.|
| [`TemplateWrapper`](../docs/classes/Twig/TemplateWrapper.md) | Exposes a template to userland.|
| [`Token`](../docs/classes/Twig/Token.md) | Represents a Token.|
| [`TokenStream`](../docs/classes/Twig/TokenStream.md) | Represents a token stream.|
| [`TwigFilter`](../docs/classes/Twig/TwigFilter.md) | Represents a template filter.|
| [`TwigFunction`](../docs/classes/Twig/TwigFunction.md) | Represents a template function.|
| [`TwigTest`](../docs/classes/Twig/TwigTest.md) | Represents a template test.|

### \Twig\Cache

#### Classes

| Class | Description |
|-------|-------------|
| [`FilesystemCache`](../docs/classes/Twig/Cache/FilesystemCache.md) | Implements a cache on the filesystem.|
| [`NullCache`](../docs/classes/Twig/Cache/NullCache.md) | Implements a no-cache strategy.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`CacheInterface`](../docs/classes/Twig/Cache/CacheInterface.md) | Interface implemented by cache classes.|

### \Twig\Error

#### Classes

| Class | Description |
|-------|-------------|
| [`Error`](../docs/classes/Twig/Error/Error.md) | Twig base exception.|
| [`LoaderError`](../docs/classes/Twig/Error/LoaderError.md) | Exception thrown when an error occurs during template loading.|
| [`RuntimeError`](../docs/classes/Twig/Error/RuntimeError.md) | Exception thrown when an error occurs at runtime.|
| [`SyntaxError`](../docs/classes/Twig/Error/SyntaxError.md) | \Exception thrown when a syntax error occurs during lexing or parsing of a template.|

### \Twig\Extension

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractExtension`](../docs/classes/Twig/Extension/AbstractExtension.md) | |
| [`OptimizerExtension`](../docs/classes/Twig/Extension/OptimizerExtension.md) | |
| [`ProfilerExtension`](../docs/classes/Twig/Extension/ProfilerExtension.md) | |
| [`SandboxExtension`](../docs/classes/Twig/Extension/SandboxExtension.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExtensionInterface`](../docs/classes/Twig/Extension/ExtensionInterface.md) | Interface implemented by extension classes.|
| [`GlobalsInterface`](../docs/classes/Twig/Extension/GlobalsInterface.md) | Enables usage of the deprecated Twig\Extension\AbstractExtension::getGlobals() method.|
| [`InitRuntimeInterface`](../docs/classes/Twig/Extension/InitRuntimeInterface.md) | Enables usage of the deprecated Twig\Extension\AbstractExtension::initRuntime() method.|
| [`RuntimeExtensionInterface`](../docs/classes/Twig/Extension/RuntimeExtensionInterface.md) | |

### \Twig\Loader

#### Classes

| Class | Description |
|-------|-------------|
| [`ArrayLoader`](../docs/classes/Twig/Loader/ArrayLoader.md) | Loads a template from an array.|
| [`ChainLoader`](../docs/classes/Twig/Loader/ChainLoader.md) | Loads templates from other loaders.|
| [`FilesystemLoader`](../docs/classes/Twig/Loader/FilesystemLoader.md) | Loads template from the filesystem.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExistsLoaderInterface`](../docs/classes/Twig/Loader/ExistsLoaderInterface.md) | Adds an exists() method for loaders.|
| [`LoaderInterface`](../docs/classes/Twig/Loader/LoaderInterface.md) | Interface all loaders must implement.|
| [`SourceContextLoaderInterface`](../docs/classes/Twig/Loader/SourceContextLoaderInterface.md) | Adds a getSourceContext() method for loaders.|

### \Twig\Node

#### Classes

| Class | Description |
|-------|-------------|
| [`AutoEscapeNode`](../docs/classes/Twig/Node/AutoEscapeNode.md) | Represents an autoescape node.|
| [`BlockNode`](../docs/classes/Twig/Node/BlockNode.md) | Represents a block node.|
| [`BlockReferenceNode`](../docs/classes/Twig/Node/BlockReferenceNode.md) | Represents a block call node.|
| [`BodyNode`](../docs/classes/Twig/Node/BodyNode.md) | Represents a body node.|
| [`CheckSecurityCallNode`](../docs/classes/Twig/Node/CheckSecurityCallNode.md) | Represents a node in the AST.|
| [`CheckSecurityNode`](../docs/classes/Twig/Node/CheckSecurityNode.md) | Represents a node in the AST.|
| [`CheckToStringNode`](../docs/classes/Twig/Node/CheckToStringNode.md) | Checks if casting an expression to __toString() is allowed by the sandbox.|
| [`DeprecatedNode`](../docs/classes/Twig/Node/DeprecatedNode.md) | Represents a deprecated node.|
| [`DoNode`](../docs/classes/Twig/Node/DoNode.md) | Represents a do node.|
| [`EmbedNode`](../docs/classes/Twig/Node/EmbedNode.md) | Represents an embed node.|
| [`FlushNode`](../docs/classes/Twig/Node/FlushNode.md) | Represents a flush node.|
| [`ForLoopNode`](../docs/classes/Twig/Node/ForLoopNode.md) | Internal node used by the for node.|
| [`ForNode`](../docs/classes/Twig/Node/ForNode.md) | Represents a for node.|
| [`IfNode`](../docs/classes/Twig/Node/IfNode.md) | Represents an if node.|
| [`ImportNode`](../docs/classes/Twig/Node/ImportNode.md) | Represents an import node.|
| [`IncludeNode`](../docs/classes/Twig/Node/IncludeNode.md) | Represents an include node.|
| [`MacroNode`](../docs/classes/Twig/Node/MacroNode.md) | Represents a macro node.|
| [`ModuleNode`](../docs/classes/Twig/Node/ModuleNode.md) | Represents a module node.|
| [`Node`](../docs/classes/Twig/Node/Node.md) | Represents a node in the AST.|
| [`PrintNode`](../docs/classes/Twig/Node/PrintNode.md) | Represents a node that outputs an expression.|
| [`SandboxNode`](../docs/classes/Twig/Node/SandboxNode.md) | Represents a sandbox node.|
| [`SandboxedPrintNode`](../docs/classes/Twig/Node/SandboxedPrintNode.md) | Adds a check for the __toString() method when the variable is an object and the sandbox is activated.|
| [`SetNode`](../docs/classes/Twig/Node/SetNode.md) | Represents a set node.|
| [`SpacelessNode`](../docs/classes/Twig/Node/SpacelessNode.md) | Represents a spaceless node.|
| [`TextNode`](../docs/classes/Twig/Node/TextNode.md) | Represents a text node.|
| [`WithNode`](../docs/classes/Twig/Node/WithNode.md) | Represents a nested &quot;with&quot; scope.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`NodeCaptureInterface`](../docs/classes/Twig/Node/NodeCaptureInterface.md) | Represents a node that captures any nested displayable nodes.|
| [`NodeOutputInterface`](../docs/classes/Twig/Node/NodeOutputInterface.md) | Represents a displayable node in the AST.|

### \Twig\NodeVisitor

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractNodeVisitor`](../docs/classes/Twig/NodeVisitor/AbstractNodeVisitor.md) | Used to make node visitors compatible with Twig 1.x and 2.x.|
| [`EscaperNodeVisitor`](../docs/classes/Twig/NodeVisitor/EscaperNodeVisitor.md) | Used to make node visitors compatible with Twig 1.x and 2.x.|
| [`OptimizerNodeVisitor`](../docs/classes/Twig/NodeVisitor/OptimizerNodeVisitor.md) | Tries to optimize the AST.|
| [`SafeAnalysisNodeVisitor`](../docs/classes/Twig/NodeVisitor/SafeAnalysisNodeVisitor.md) | Used to make node visitors compatible with Twig 1.x and 2.x.|
| [`SandboxNodeVisitor`](../docs/classes/Twig/NodeVisitor/SandboxNodeVisitor.md) | Used to make node visitors compatible with Twig 1.x and 2.x.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`NodeVisitorInterface`](../docs/classes/Twig/NodeVisitor/NodeVisitorInterface.md) | Interface for node visitor classes.|

### \Twig\Node\Expression

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractExpression`](../docs/classes/Twig/Node/Expression/AbstractExpression.md) | Abstract class for all nodes that represents an expression.|
| [`ArrayExpression`](../docs/classes/Twig/Node/Expression/ArrayExpression.md) | Abstract class for all nodes that represents an expression.|
| [`ArrowFunctionExpression`](../docs/classes/Twig/Node/Expression/ArrowFunctionExpression.md) | Represents an arrow function.|
| [`AssignNameExpression`](../docs/classes/Twig/Node/Expression/AssignNameExpression.md) | Abstract class for all nodes that represents an expression.|
| [`BlockReferenceExpression`](../docs/classes/Twig/Node/Expression/BlockReferenceExpression.md) | Represents a block call node.|
| [`CallExpression`](../docs/classes/Twig/Node/Expression/CallExpression.md) | Abstract class for all nodes that represents an expression.|
| [`ConditionalExpression`](../docs/classes/Twig/Node/Expression/ConditionalExpression.md) | Abstract class for all nodes that represents an expression.|
| [`ConstantExpression`](../docs/classes/Twig/Node/Expression/ConstantExpression.md) | Abstract class for all nodes that represents an expression.|
| [`FilterExpression`](../docs/classes/Twig/Node/Expression/FilterExpression.md) | Abstract class for all nodes that represents an expression.|
| [`FunctionExpression`](../docs/classes/Twig/Node/Expression/FunctionExpression.md) | Abstract class for all nodes that represents an expression.|
| [`GetAttrExpression`](../docs/classes/Twig/Node/Expression/GetAttrExpression.md) | Abstract class for all nodes that represents an expression.|
| [`MethodCallExpression`](../docs/classes/Twig/Node/Expression/MethodCallExpression.md) | Abstract class for all nodes that represents an expression.|
| [`NameExpression`](../docs/classes/Twig/Node/Expression/NameExpression.md) | Abstract class for all nodes that represents an expression.|
| [`NullCoalesceExpression`](../docs/classes/Twig/Node/Expression/NullCoalesceExpression.md) | Abstract class for all nodes that represents an expression.|
| [`ParentExpression`](../docs/classes/Twig/Node/Expression/ParentExpression.md) | Represents a parent node.|
| [`TempNameExpression`](../docs/classes/Twig/Node/Expression/TempNameExpression.md) | Abstract class for all nodes that represents an expression.|
| [`TestExpression`](../docs/classes/Twig/Node/Expression/TestExpression.md) | Abstract class for all nodes that represents an expression.|

### \Twig\Node\Expression\Binary

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractBinary`](../docs/classes/Twig/Node/Expression/Binary/AbstractBinary.md) | Abstract class for all nodes that represents an expression.|
| [`AddBinary`](../docs/classes/Twig/Node/Expression/Binary/AddBinary.md) | Abstract class for all nodes that represents an expression.|
| [`AndBinary`](../docs/classes/Twig/Node/Expression/Binary/AndBinary.md) | Abstract class for all nodes that represents an expression.|
| [`BitwiseAndBinary`](../docs/classes/Twig/Node/Expression/Binary/BitwiseAndBinary.md) | Abstract class for all nodes that represents an expression.|
| [`BitwiseOrBinary`](../docs/classes/Twig/Node/Expression/Binary/BitwiseOrBinary.md) | Abstract class for all nodes that represents an expression.|
| [`BitwiseXorBinary`](../docs/classes/Twig/Node/Expression/Binary/BitwiseXorBinary.md) | Abstract class for all nodes that represents an expression.|
| [`ConcatBinary`](../docs/classes/Twig/Node/Expression/Binary/ConcatBinary.md) | Abstract class for all nodes that represents an expression.|
| [`DivBinary`](../docs/classes/Twig/Node/Expression/Binary/DivBinary.md) | Abstract class for all nodes that represents an expression.|
| [`EndsWithBinary`](../docs/classes/Twig/Node/Expression/Binary/EndsWithBinary.md) | Abstract class for all nodes that represents an expression.|
| [`EqualBinary`](../docs/classes/Twig/Node/Expression/Binary/EqualBinary.md) | Abstract class for all nodes that represents an expression.|
| [`FloorDivBinary`](../docs/classes/Twig/Node/Expression/Binary/FloorDivBinary.md) | Abstract class for all nodes that represents an expression.|
| [`GreaterBinary`](../docs/classes/Twig/Node/Expression/Binary/GreaterBinary.md) | Abstract class for all nodes that represents an expression.|
| [`GreaterEqualBinary`](../docs/classes/Twig/Node/Expression/Binary/GreaterEqualBinary.md) | Abstract class for all nodes that represents an expression.|
| [`InBinary`](../docs/classes/Twig/Node/Expression/Binary/InBinary.md) | Abstract class for all nodes that represents an expression.|
| [`LessBinary`](../docs/classes/Twig/Node/Expression/Binary/LessBinary.md) | Abstract class for all nodes that represents an expression.|
| [`LessEqualBinary`](../docs/classes/Twig/Node/Expression/Binary/LessEqualBinary.md) | Abstract class for all nodes that represents an expression.|
| [`MatchesBinary`](../docs/classes/Twig/Node/Expression/Binary/MatchesBinary.md) | Abstract class for all nodes that represents an expression.|
| [`ModBinary`](../docs/classes/Twig/Node/Expression/Binary/ModBinary.md) | Abstract class for all nodes that represents an expression.|
| [`MulBinary`](../docs/classes/Twig/Node/Expression/Binary/MulBinary.md) | Abstract class for all nodes that represents an expression.|
| [`NotEqualBinary`](../docs/classes/Twig/Node/Expression/Binary/NotEqualBinary.md) | Abstract class for all nodes that represents an expression.|
| [`NotInBinary`](../docs/classes/Twig/Node/Expression/Binary/NotInBinary.md) | Abstract class for all nodes that represents an expression.|
| [`OrBinary`](../docs/classes/Twig/Node/Expression/Binary/OrBinary.md) | Abstract class for all nodes that represents an expression.|
| [`PowerBinary`](../docs/classes/Twig/Node/Expression/Binary/PowerBinary.md) | Abstract class for all nodes that represents an expression.|
| [`RangeBinary`](../docs/classes/Twig/Node/Expression/Binary/RangeBinary.md) | Abstract class for all nodes that represents an expression.|
| [`StartsWithBinary`](../docs/classes/Twig/Node/Expression/Binary/StartsWithBinary.md) | Abstract class for all nodes that represents an expression.|
| [`SubBinary`](../docs/classes/Twig/Node/Expression/Binary/SubBinary.md) | Abstract class for all nodes that represents an expression.|

### \Twig\Node\Expression\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`DefaultFilter`](../docs/classes/Twig/Node/Expression/Filter/DefaultFilter.md) | Returns the value or the default value when it is undefined or empty.|

### \Twig\Node\Expression\Test

#### Classes

| Class | Description |
|-------|-------------|
| [`ConstantTest`](../docs/classes/Twig/Node/Expression/Test/ConstantTest.md) | Checks if a variable is the exact same value as a constant.|
| [`DefinedTest`](../docs/classes/Twig/Node/Expression/Test/DefinedTest.md) | Checks if a variable is defined in the current context.|
| [`DivisiblebyTest`](../docs/classes/Twig/Node/Expression/Test/DivisiblebyTest.md) | Checks if a variable is divisible by a number.|
| [`EvenTest`](../docs/classes/Twig/Node/Expression/Test/EvenTest.md) | Checks if a number is even.|
| [`NullTest`](../docs/classes/Twig/Node/Expression/Test/NullTest.md) | Checks that a variable is null.|
| [`OddTest`](../docs/classes/Twig/Node/Expression/Test/OddTest.md) | Checks if a number is odd.|
| [`SameasTest`](../docs/classes/Twig/Node/Expression/Test/SameasTest.md) | Checks if a variable is the same as another one (=== in PHP).|

### \Twig\Node\Expression\Unary

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractUnary`](../docs/classes/Twig/Node/Expression/Unary/AbstractUnary.md) | Abstract class for all nodes that represents an expression.|
| [`NegUnary`](../docs/classes/Twig/Node/Expression/Unary/NegUnary.md) | Abstract class for all nodes that represents an expression.|
| [`NotUnary`](../docs/classes/Twig/Node/Expression/Unary/NotUnary.md) | Abstract class for all nodes that represents an expression.|
| [`PosUnary`](../docs/classes/Twig/Node/Expression/Unary/PosUnary.md) | Abstract class for all nodes that represents an expression.|

### \Twig\Profiler

#### Classes

| Class | Description |
|-------|-------------|
| [`Profile`](../docs/classes/Twig/Profiler/Profile.md) | |

### \Twig\Profiler\Dumper

#### Classes

| Class | Description |
|-------|-------------|
| [`BaseDumper`](../docs/classes/Twig/Profiler/Dumper/BaseDumper.md) | |
| [`BlackfireDumper`](../docs/classes/Twig/Profiler/Dumper/BlackfireDumper.md) | |
| [`HtmlDumper`](../docs/classes/Twig/Profiler/Dumper/HtmlDumper.md) | |
| [`TextDumper`](../docs/classes/Twig/Profiler/Dumper/TextDumper.md) | |

### \Twig\Profiler\Node

#### Classes

| Class | Description |
|-------|-------------|
| [`EnterProfileNode`](../docs/classes/Twig/Profiler/Node/EnterProfileNode.md) | Represents a profile enter node.|
| [`LeaveProfileNode`](../docs/classes/Twig/Profiler/Node/LeaveProfileNode.md) | Represents a profile leave node.|

### \Twig\Profiler\NodeVisitor

#### Classes

| Class | Description |
|-------|-------------|
| [`ProfilerNodeVisitor`](../docs/classes/Twig/Profiler/NodeVisitor/ProfilerNodeVisitor.md) | Used to make node visitors compatible with Twig 1.x and 2.x.|

### \Twig\RuntimeLoader

#### Classes

| Class | Description |
|-------|-------------|
| [`ContainerRuntimeLoader`](../docs/classes/Twig/RuntimeLoader/ContainerRuntimeLoader.md) | Lazily loads Twig runtime implementations from a PSR-11 container.|
| [`FactoryRuntimeLoader`](../docs/classes/Twig/RuntimeLoader/FactoryRuntimeLoader.md) | Lazy loads the runtime implementations for a Twig element.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`RuntimeLoaderInterface`](../docs/classes/Twig/RuntimeLoader/RuntimeLoaderInterface.md) | Creates runtime implementations for Twig elements (filters/functions/tests).|

### \Twig\Sandbox

#### Classes

| Class | Description |
|-------|-------------|
| [`SecurityError`](../docs/classes/Twig/Sandbox/SecurityError.md) | Exception thrown when a security error occurs at runtime.|
| [`SecurityNotAllowedFilterError`](../docs/classes/Twig/Sandbox/SecurityNotAllowedFilterError.md) | Exception thrown when a not allowed filter is used in a template.|
| [`SecurityNotAllowedFunctionError`](../docs/classes/Twig/Sandbox/SecurityNotAllowedFunctionError.md) | Exception thrown when a not allowed function is used in a template.|
| [`SecurityNotAllowedMethodError`](../docs/classes/Twig/Sandbox/SecurityNotAllowedMethodError.md) | Exception thrown when a not allowed class method is used in a template.|
| [`SecurityNotAllowedPropertyError`](../docs/classes/Twig/Sandbox/SecurityNotAllowedPropertyError.md) | Exception thrown when a not allowed class property is used in a template.|
| [`SecurityNotAllowedTagError`](../docs/classes/Twig/Sandbox/SecurityNotAllowedTagError.md) | Exception thrown when a not allowed tag is used in a template.|
| [`SecurityPolicy`](../docs/classes/Twig/Sandbox/SecurityPolicy.md) | Represents a security policy which need to be enforced when sandbox mode is enabled.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`SecurityPolicyInterface`](../docs/classes/Twig/Sandbox/SecurityPolicyInterface.md) | Interface that all security policy classes must implements.|

### \Twig\Test

#### Classes

| Class | Description |
|-------|-------------|
| [`IntegrationTestCase`](../docs/classes/Twig/Test/IntegrationTestCase.md) | Integration test helper.|
| [`NodeTestCase`](../docs/classes/Twig/Test/NodeTestCase.md) | |

### \Twig\TokenParser

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractTokenParser`](../docs/classes/Twig/TokenParser/AbstractTokenParser.md) | Base class for all token parsers.|
| [`ApplyTokenParser`](../docs/classes/Twig/TokenParser/ApplyTokenParser.md) | Applies filters on a section of a template.|
| [`AutoEscapeTokenParser`](../docs/classes/Twig/TokenParser/AutoEscapeTokenParser.md) | Marks a section of a template to be escaped or not.|
| [`BlockTokenParser`](../docs/classes/Twig/TokenParser/BlockTokenParser.md) | Marks a section of a template as being reusable.|
| [`DeprecatedTokenParser`](../docs/classes/Twig/TokenParser/DeprecatedTokenParser.md) | Deprecates a section of a template.|
| [`DoTokenParser`](../docs/classes/Twig/TokenParser/DoTokenParser.md) | Evaluates an expression, discarding the returned value.|
| [`EmbedTokenParser`](../docs/classes/Twig/TokenParser/EmbedTokenParser.md) | Embeds a template.|
| [`ExtendsTokenParser`](../docs/classes/Twig/TokenParser/ExtendsTokenParser.md) | Extends a template by another one.|
| [`FilterTokenParser`](../docs/classes/Twig/TokenParser/FilterTokenParser.md) | Filters a section of a template by applying filters.|
| [`FlushTokenParser`](../docs/classes/Twig/TokenParser/FlushTokenParser.md) | Flushes the output to the client.|
| [`ForTokenParser`](../docs/classes/Twig/TokenParser/ForTokenParser.md) | Loops over each item of a sequence.|
| [`FromTokenParser`](../docs/classes/Twig/TokenParser/FromTokenParser.md) | Imports macros.|
| [`IfTokenParser`](../docs/classes/Twig/TokenParser/IfTokenParser.md) | Tests a condition.|
| [`ImportTokenParser`](../docs/classes/Twig/TokenParser/ImportTokenParser.md) | Imports macros.|
| [`IncludeTokenParser`](../docs/classes/Twig/TokenParser/IncludeTokenParser.md) | Includes a template.|
| [`MacroTokenParser`](../docs/classes/Twig/TokenParser/MacroTokenParser.md) | Defines a macro.|
| [`SandboxTokenParser`](../docs/classes/Twig/TokenParser/SandboxTokenParser.md) | Marks a section of a template as untrusted code that must be evaluated in the sandbox mode.|
| [`SetTokenParser`](../docs/classes/Twig/TokenParser/SetTokenParser.md) | Defines a variable.|
| [`SpacelessTokenParser`](../docs/classes/Twig/TokenParser/SpacelessTokenParser.md) | Remove whitespaces between HTML tags.|
| [`UseTokenParser`](../docs/classes/Twig/TokenParser/UseTokenParser.md) | Imports blocks defined in another template into the current template.|
| [`WithTokenParser`](../docs/classes/Twig/TokenParser/WithTokenParser.md) | Creates a nested scope.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`TokenParserInterface`](../docs/classes/Twig/TokenParser/TokenParserInterface.md) | Interface implemented by token parsers.|

### \Twig\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`DeprecationCollector`](../docs/classes/Twig/Util/DeprecationCollector.md) | |
| [`TemplateDirIterator`](../docs/classes/Twig/Util/TemplateDirIterator.md) | |

### \Webmozart\Assert

#### Classes

| Class | Description |
|-------|-------------|
| [`Assert`](../docs/classes/Webmozart/Assert/Assert.md) | Efficient assertions to validate the input/output of your methods.|
| [`InvalidArgumentException`](../docs/classes/Webmozart/Assert/InvalidArgumentException.md) | |

#### Traits

| Trait | Description |
|-------|-------------|
| [`Mixin`](../docs/classes/Webmozart/Assert/Mixin.md) | This trait provides nurllOr*, all* and allNullOr* variants of assertion base methods.|

### \ZendBench\Stdlib

#### Classes

| Class | Description |
|-------|-------------|
| [`ExtractPriorityQueue`](../docs/classes/ZendBench/Stdlib/ExtractPriorityQueue.md) | |
| [`InsertPriorityQueue`](../docs/classes/ZendBench/Stdlib/InsertPriorityQueue.md) | |
| [`RemovePriorityQueue`](../docs/classes/ZendBench/Stdlib/RemovePriorityQueue.md) | |

### \Zend\Cache

#### Classes

| Class | Description |
|-------|-------------|
| [`PatternFactory`](../docs/classes/Zend/Cache/PatternFactory.md) | |
| [`PatternPluginManager`](../docs/classes/Zend/Cache/PatternPluginManager.md) | Plugin manager implementation for cache pattern adapters|
| [`StorageFactory`](../docs/classes/Zend/Cache/StorageFactory.md) | |

### \Zend\Cache\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`BadMethodCallException`](../docs/classes/Zend/Cache/Exception/BadMethodCallException.md) | |
| [`ExtensionNotLoadedException`](../docs/classes/Zend/Cache/Exception/ExtensionNotLoadedException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/Cache/Exception/InvalidArgumentException.md) | |
| [`LogicException`](../docs/classes/Zend/Cache/Exception/LogicException.md) | |
| [`MissingDependencyException`](../docs/classes/Zend/Cache/Exception/MissingDependencyException.md) | |
| [`MissingKeyException`](../docs/classes/Zend/Cache/Exception/MissingKeyException.md) | |
| [`OutOfSpaceException`](../docs/classes/Zend/Cache/Exception/OutOfSpaceException.md) | |
| [`RuntimeException`](../docs/classes/Zend/Cache/Exception/RuntimeException.md) | |
| [`UnexpectedValueException`](../docs/classes/Zend/Cache/Exception/UnexpectedValueException.md) | |
| [`UnsupportedMethodCallException`](../docs/classes/Zend/Cache/Exception/UnsupportedMethodCallException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Cache/Exception/ExceptionInterface.md) | |

### \Zend\Cache\Pattern

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractPattern`](../docs/classes/Zend/Cache/Pattern/AbstractPattern.md) | |
| [`CallbackCache`](../docs/classes/Zend/Cache/Pattern/CallbackCache.md) | |
| [`CaptureCache`](../docs/classes/Zend/Cache/Pattern/CaptureCache.md) | |
| [`ClassCache`](../docs/classes/Zend/Cache/Pattern/ClassCache.md) | |
| [`ObjectCache`](../docs/classes/Zend/Cache/Pattern/ObjectCache.md) | |
| [`OutputCache`](../docs/classes/Zend/Cache/Pattern/OutputCache.md) | |
| [`PatternOptions`](../docs/classes/Zend/Cache/Pattern/PatternOptions.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`PatternInterface`](../docs/classes/Zend/Cache/Pattern/PatternInterface.md) | |

### \Zend\Cache\Service

#### Classes

| Class | Description |
|-------|-------------|
| [`StorageCacheAbstractServiceFactory`](../docs/classes/Zend/Cache/Service/StorageCacheAbstractServiceFactory.md) | Storage cache factory for multiple caches.|
| [`StorageCacheFactory`](../docs/classes/Zend/Cache/Service/StorageCacheFactory.md) | Storage cache factory.|

### \Zend\Cache\Storage

#### Classes

| Class | Description |
|-------|-------------|
| [`AdapterPluginManager`](../docs/classes/Zend/Cache/Storage/AdapterPluginManager.md) | Plugin manager implementation for cache storage adapters|
| [`Capabilities`](../docs/classes/Zend/Cache/Storage/Capabilities.md) | |
| [`Event`](../docs/classes/Zend/Cache/Storage/Event.md) | Representation of an event|
| [`ExceptionEvent`](../docs/classes/Zend/Cache/Storage/ExceptionEvent.md) | Representation of an event|
| [`PluginManager`](../docs/classes/Zend/Cache/Storage/PluginManager.md) | Plugin manager implementation for cache plugins|
| [`PostEvent`](../docs/classes/Zend/Cache/Storage/PostEvent.md) | Representation of an event|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`AvailableSpaceCapableInterface`](../docs/classes/Zend/Cache/Storage/AvailableSpaceCapableInterface.md) | |
| [`ClearByNamespaceInterface`](../docs/classes/Zend/Cache/Storage/ClearByNamespaceInterface.md) | |
| [`ClearByPrefixInterface`](../docs/classes/Zend/Cache/Storage/ClearByPrefixInterface.md) | |
| [`ClearExpiredInterface`](../docs/classes/Zend/Cache/Storage/ClearExpiredInterface.md) | |
| [`FlushableInterface`](../docs/classes/Zend/Cache/Storage/FlushableInterface.md) | |
| [`IterableInterface`](../docs/classes/Zend/Cache/Storage/IterableInterface.md) | |
| [`IteratorInterface`](../docs/classes/Zend/Cache/Storage/IteratorInterface.md) | |
| [`OptimizableInterface`](../docs/classes/Zend/Cache/Storage/OptimizableInterface.md) | |
| [`StorageInterface`](../docs/classes/Zend/Cache/Storage/StorageInterface.md) | |
| [`TaggableInterface`](../docs/classes/Zend/Cache/Storage/TaggableInterface.md) | |
| [`TotalSpaceCapableInterface`](../docs/classes/Zend/Cache/Storage/TotalSpaceCapableInterface.md) | |

### \Zend\Cache\Storage\Adapter

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractAdapter`](../docs/classes/Zend/Cache/Storage/Adapter/AbstractAdapter.md) | |
| [`AbstractZendServer`](../docs/classes/Zend/Cache/Storage/Adapter/AbstractZendServer.md) | |
| [`AdapterOptions`](../docs/classes/Zend/Cache/Storage/Adapter/AdapterOptions.md) | Unless otherwise marked, all options in this class affect all adapters.|
| [`Apc`](../docs/classes/Zend/Cache/Storage/Adapter/Apc.md) | |
| [`ApcIterator`](../docs/classes/Zend/Cache/Storage/Adapter/ApcIterator.md) | |
| [`ApcOptions`](../docs/classes/Zend/Cache/Storage/Adapter/ApcOptions.md) | These are options specific to the APC adapter|
| [`BlackHole`](../docs/classes/Zend/Cache/Storage/Adapter/BlackHole.md) | |
| [`Dba`](../docs/classes/Zend/Cache/Storage/Adapter/Dba.md) | |
| [`DbaIterator`](../docs/classes/Zend/Cache/Storage/Adapter/DbaIterator.md) | |
| [`DbaOptions`](../docs/classes/Zend/Cache/Storage/Adapter/DbaOptions.md) | These are options specific to the APC adapter|
| [`Filesystem`](../docs/classes/Zend/Cache/Storage/Adapter/Filesystem.md) | |
| [`FilesystemIterator`](../docs/classes/Zend/Cache/Storage/Adapter/FilesystemIterator.md) | |
| [`FilesystemOptions`](../docs/classes/Zend/Cache/Storage/Adapter/FilesystemOptions.md) | These are options specific to the Filesystem adapter|
| [`KeyListIterator`](../docs/classes/Zend/Cache/Storage/Adapter/KeyListIterator.md) | |
| [`Memcache`](../docs/classes/Zend/Cache/Storage/Adapter/Memcache.md) | |
| [`MemcacheOptions`](../docs/classes/Zend/Cache/Storage/Adapter/MemcacheOptions.md) | These are options specific to the Memcache adapter|
| [`MemcacheResourceManager`](../docs/classes/Zend/Cache/Storage/Adapter/MemcacheResourceManager.md) | This is a resource manager for memcache|
| [`Memcached`](../docs/classes/Zend/Cache/Storage/Adapter/Memcached.md) | |
| [`MemcachedOptions`](../docs/classes/Zend/Cache/Storage/Adapter/MemcachedOptions.md) | These are options specific to the Memcached adapter|
| [`MemcachedResourceManager`](../docs/classes/Zend/Cache/Storage/Adapter/MemcachedResourceManager.md) | This is a resource manager for memcached|
| [`Memory`](../docs/classes/Zend/Cache/Storage/Adapter/Memory.md) | |
| [`MemoryOptions`](../docs/classes/Zend/Cache/Storage/Adapter/MemoryOptions.md) | These are options specific to the APC adapter|
| [`MongoDb`](../docs/classes/Zend/Cache/Storage/Adapter/MongoDb.md) | |
| [`MongoDbOptions`](../docs/classes/Zend/Cache/Storage/Adapter/MongoDbOptions.md) | Unless otherwise marked, all options in this class affect all adapters.|
| [`MongoDbResourceManager`](../docs/classes/Zend/Cache/Storage/Adapter/MongoDbResourceManager.md) | |
| [`Redis`](../docs/classes/Zend/Cache/Storage/Adapter/Redis.md) | |
| [`RedisOptions`](../docs/classes/Zend/Cache/Storage/Adapter/RedisOptions.md) | Unless otherwise marked, all options in this class affect all adapters.|
| [`RedisResourceManager`](../docs/classes/Zend/Cache/Storage/Adapter/RedisResourceManager.md) | This is a resource manager for redis|
| [`Session`](../docs/classes/Zend/Cache/Storage/Adapter/Session.md) | |
| [`SessionOptions`](../docs/classes/Zend/Cache/Storage/Adapter/SessionOptions.md) | These are options specific to the APC adapter|
| [`WinCache`](../docs/classes/Zend/Cache/Storage/Adapter/WinCache.md) | |
| [`WinCacheOptions`](../docs/classes/Zend/Cache/Storage/Adapter/WinCacheOptions.md) | These are options specific to the APC adapter|
| [`XCache`](../docs/classes/Zend/Cache/Storage/Adapter/XCache.md) | |
| [`XCacheOptions`](../docs/classes/Zend/Cache/Storage/Adapter/XCacheOptions.md) | These are options specific to the XCache adapter|
| [`ZendServerDisk`](../docs/classes/Zend/Cache/Storage/Adapter/ZendServerDisk.md) | |
| [`ZendServerShm`](../docs/classes/Zend/Cache/Storage/Adapter/ZendServerShm.md) | |

### \Zend\Cache\Storage\Plugin

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractPlugin`](../docs/classes/Zend/Cache/Storage/Plugin/AbstractPlugin.md) | Abstract aggregate listener|
| [`ClearExpiredByFactor`](../docs/classes/Zend/Cache/Storage/Plugin/ClearExpiredByFactor.md) | Abstract aggregate listener|
| [`ExceptionHandler`](../docs/classes/Zend/Cache/Storage/Plugin/ExceptionHandler.md) | Abstract aggregate listener|
| [`IgnoreUserAbort`](../docs/classes/Zend/Cache/Storage/Plugin/IgnoreUserAbort.md) | Abstract aggregate listener|
| [`OptimizeByFactor`](../docs/classes/Zend/Cache/Storage/Plugin/OptimizeByFactor.md) | Abstract aggregate listener|
| [`PluginOptions`](../docs/classes/Zend/Cache/Storage/Plugin/PluginOptions.md) | |
| [`Serializer`](../docs/classes/Zend/Cache/Storage/Plugin/Serializer.md) | Abstract aggregate listener|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`PluginInterface`](../docs/classes/Zend/Cache/Storage/Plugin/PluginInterface.md) | Interface for self-registering event listeners.|

### \Zend\Config

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractConfigFactory`](../docs/classes/Zend/Config/AbstractConfigFactory.md) | Class AbstractConfigFactory|
| [`Config`](../docs/classes/Zend/Config/Config.md) | Provides a property based interface to an array.|
| [`Factory`](../docs/classes/Zend/Config/Factory.md) | |
| [`ReaderPluginManager`](../docs/classes/Zend/Config/ReaderPluginManager.md) | ServiceManager implementation for managing plugins|
| [`WriterPluginManager`](../docs/classes/Zend/Config/WriterPluginManager.md) | ServiceManager implementation for managing plugins|

### \Zend\Config\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`InvalidArgumentException`](../docs/classes/Zend/Config/Exception/InvalidArgumentException.md) | |
| [`RuntimeException`](../docs/classes/Zend/Config/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Config/Exception/ExceptionInterface.md) | |

### \Zend\Config\Processor

#### Classes

| Class | Description |
|-------|-------------|
| [`Constant`](../docs/classes/Zend/Config/Processor/Constant.md) | |
| [`Filter`](../docs/classes/Zend/Config/Processor/Filter.md) | |
| [`Queue`](../docs/classes/Zend/Config/Processor/Queue.md) | Re-usable, serializable priority queue implementation|
| [`Token`](../docs/classes/Zend/Config/Processor/Token.md) | |
| [`Translator`](../docs/classes/Zend/Config/Processor/Translator.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ProcessorInterface`](../docs/classes/Zend/Config/Processor/ProcessorInterface.md) | |

### \Zend\Config\Reader

#### Classes

| Class | Description |
|-------|-------------|
| [`Ini`](../docs/classes/Zend/Config/Reader/Ini.md) | INI config reader.|
| [`JavaProperties`](../docs/classes/Zend/Config/Reader/JavaProperties.md) | Java-style properties config reader.|
| [`Json`](../docs/classes/Zend/Config/Reader/Json.md) | JSON config reader.|
| [`Xml`](../docs/classes/Zend/Config/Reader/Xml.md) | XML config reader.|
| [`Yaml`](../docs/classes/Zend/Config/Reader/Yaml.md) | YAML config reader.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ReaderInterface`](../docs/classes/Zend/Config/Reader/ReaderInterface.md) | |

### \Zend\Config\Writer

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractWriter`](../docs/classes/Zend/Config/Writer/AbstractWriter.md) | |
| [`Ini`](../docs/classes/Zend/Config/Writer/Ini.md) | |
| [`Json`](../docs/classes/Zend/Config/Writer/Json.md) | |
| [`PhpArray`](../docs/classes/Zend/Config/Writer/PhpArray.md) | |
| [`Xml`](../docs/classes/Zend/Config/Writer/Xml.md) | |
| [`Yaml`](../docs/classes/Zend/Config/Writer/Yaml.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`WriterInterface`](../docs/classes/Zend/Config/Writer/WriterInterface.md) | |

### \Zend\EventManager

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractListenerAggregate`](../docs/classes/Zend/EventManager/AbstractListenerAggregate.md) | Abstract aggregate listener|
| [`Event`](../docs/classes/Zend/EventManager/Event.md) | Representation of an event|
| [`EventManager`](../docs/classes/Zend/EventManager/EventManager.md) | Event manager: notification system|
| [`FilterChain`](../docs/classes/Zend/EventManager/FilterChain.md) | FilterChain: intercepting filter manager|
| [`GlobalEventManager`](../docs/classes/Zend/EventManager/GlobalEventManager.md) | Event manager: notification system|
| [`ResponseCollection`](../docs/classes/Zend/EventManager/ResponseCollection.md) | Collection of signal handler return values|
| [`SharedEventManager`](../docs/classes/Zend/EventManager/SharedEventManager.md) | Shared/contextual EventManager|
| [`StaticEventManager`](../docs/classes/Zend/EventManager/StaticEventManager.md) | Static version of EventManager|

#### Traits

| Trait | Description |
|-------|-------------|
| [`EventManagerAwareTrait`](../docs/classes/Zend/EventManager/EventManagerAwareTrait.md) | A trait for objects that provide events.|
| [`ListenerAggregateTrait`](../docs/classes/Zend/EventManager/ListenerAggregateTrait.md) | Provides logic to easily create aggregate listeners, without worrying about<br />manually detaching events|
| [`ProvidesEvents`](../docs/classes/Zend/EventManager/ProvidesEvents.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`EventInterface`](../docs/classes/Zend/EventManager/EventInterface.md) | Representation of an event|
| [`EventManagerAwareInterface`](../docs/classes/Zend/EventManager/EventManagerAwareInterface.md) | Interface to automate setter injection for an EventManager instance|
| [`EventManagerInterface`](../docs/classes/Zend/EventManager/EventManagerInterface.md) | Interface for messengers|
| [`EventsCapableInterface`](../docs/classes/Zend/EventManager/EventsCapableInterface.md) | Interface providing events that can be attached, detached and triggered.|
| [`ListenerAggregateInterface`](../docs/classes/Zend/EventManager/ListenerAggregateInterface.md) | Interface for self-registering event listeners.|
| [`SharedEventAggregateAwareInterface`](../docs/classes/Zend/EventManager/SharedEventAggregateAwareInterface.md) | Interface for allowing attachment of shared aggregate listeners.|
| [`SharedEventManagerAwareInterface`](../docs/classes/Zend/EventManager/SharedEventManagerAwareInterface.md) | Interface to automate setter injection for a SharedEventManagerInterface instance|
| [`SharedEventManagerInterface`](../docs/classes/Zend/EventManager/SharedEventManagerInterface.md) | Interface for shared event listener collections|
| [`SharedEventsCapableInterface`](../docs/classes/Zend/EventManager/SharedEventsCapableInterface.md) | Interface indicating that an object composes or can compose a<br />SharedEventManagerInterface instance.|
| [`SharedListenerAggregateInterface`](../docs/classes/Zend/EventManager/SharedListenerAggregateInterface.md) | Interface for self-registering event listeners.|

### \Zend\EventManager\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`DomainException`](../docs/classes/Zend/EventManager/Exception/DomainException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/EventManager/Exception/InvalidArgumentException.md) | Invalid argument exception|
| [`InvalidCallbackException`](../docs/classes/Zend/EventManager/Exception/InvalidCallbackException.md) | Invalid callback exception|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/EventManager/Exception/ExceptionInterface.md) | Base exception interface|

### \Zend\EventManager\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`FilterIterator`](../docs/classes/Zend/EventManager/Filter/FilterIterator.md) | Specialized priority queue implementation for use with an intercepting<br />filter chain.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FilterInterface`](../docs/classes/Zend/EventManager/Filter/FilterInterface.md) | Interface for intercepting filter chains|

### \Zend\EventManager\Test

#### Traits

| Trait | Description |
|-------|-------------|
| [`EventListenerIntrospectionTrait`](../docs/classes/Zend/EventManager/Test/EventListenerIntrospectionTrait.md) | Trait providing utility methods and assertions for use in PHPUnit test cases.|

### \Zend\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractDateDropdown`](../docs/classes/Zend/Filter/AbstractDateDropdown.md) | |
| [`AbstractFilter`](../docs/classes/Zend/Filter/AbstractFilter.md) | |
| [`AbstractUnicode`](../docs/classes/Zend/Filter/AbstractUnicode.md) | |
| [`BaseName`](../docs/classes/Zend/Filter/BaseName.md) | |
| [`Blacklist`](../docs/classes/Zend/Filter/Blacklist.md) | |
| [`Boolean`](../docs/classes/Zend/Filter/Boolean.md) | |
| [`Callback`](../docs/classes/Zend/Filter/Callback.md) | |
| [`Compress`](../docs/classes/Zend/Filter/Compress.md) | Compresses a given string|
| [`DataUnitFormatter`](../docs/classes/Zend/Filter/DataUnitFormatter.md) | |
| [`DateSelect`](../docs/classes/Zend/Filter/DateSelect.md) | |
| [`DateTimeFormatter`](../docs/classes/Zend/Filter/DateTimeFormatter.md) | |
| [`DateTimeSelect`](../docs/classes/Zend/Filter/DateTimeSelect.md) | |
| [`Decompress`](../docs/classes/Zend/Filter/Decompress.md) | Decompresses a given string|
| [`Decrypt`](../docs/classes/Zend/Filter/Decrypt.md) | Decrypts a given string|
| [`Digits`](../docs/classes/Zend/Filter/Digits.md) | |
| [`Dir`](../docs/classes/Zend/Filter/Dir.md) | |
| [`Encrypt`](../docs/classes/Zend/Filter/Encrypt.md) | Encrypts a given string|
| [`FilterChain`](../docs/classes/Zend/Filter/FilterChain.md) | |
| [`FilterPluginManager`](../docs/classes/Zend/Filter/FilterPluginManager.md) | Plugin manager implementation for the filter chain.|
| [`HtmlEntities`](../docs/classes/Zend/Filter/HtmlEntities.md) | |
| [`Inflector`](../docs/classes/Zend/Filter/Inflector.md) | Filter chain for string inflection|
| [`Int`](../docs/classes/Zend/Filter/Int.md) | Stub class for backwards compatibility.|
| [`MonthSelect`](../docs/classes/Zend/Filter/MonthSelect.md) | |
| [`Null`](../docs/classes/Zend/Filter/Null.md) | Stub class for backwards compatibility.|
| [`PregReplace`](../docs/classes/Zend/Filter/PregReplace.md) | |
| [`RealPath`](../docs/classes/Zend/Filter/RealPath.md) | |
| [`StaticFilter`](../docs/classes/Zend/Filter/StaticFilter.md) | |
| [`StringToLower`](../docs/classes/Zend/Filter/StringToLower.md) | |
| [`StringToUpper`](../docs/classes/Zend/Filter/StringToUpper.md) | |
| [`StringTrim`](../docs/classes/Zend/Filter/StringTrim.md) | |
| [`StripNewlines`](../docs/classes/Zend/Filter/StripNewlines.md) | |
| [`StripTags`](../docs/classes/Zend/Filter/StripTags.md) | |
| [`ToInt`](../docs/classes/Zend/Filter/ToInt.md) | |
| [`ToNull`](../docs/classes/Zend/Filter/ToNull.md) | |
| [`UpperCaseWords`](../docs/classes/Zend/Filter/UpperCaseWords.md) | |
| [`UriNormalize`](../docs/classes/Zend/Filter/UriNormalize.md) | |
| [`Whitelist`](../docs/classes/Zend/Filter/Whitelist.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FilterInterface`](../docs/classes/Zend/Filter/FilterInterface.md) | |

### \Zend\Filter\Compress

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractCompressionAlgorithm`](../docs/classes/Zend/Filter/Compress/AbstractCompressionAlgorithm.md) | Abstract compression adapter|
| [`Bz2`](../docs/classes/Zend/Filter/Compress/Bz2.md) | Compression adapter for Bz2|
| [`Gz`](../docs/classes/Zend/Filter/Compress/Gz.md) | Compression adapter for Gzip (ZLib)|
| [`Lzf`](../docs/classes/Zend/Filter/Compress/Lzf.md) | Compression adapter for Lzf|
| [`Rar`](../docs/classes/Zend/Filter/Compress/Rar.md) | Compression adapter for Rar|
| [`Snappy`](../docs/classes/Zend/Filter/Compress/Snappy.md) | Compression adapter for php snappy (http://code.google.com/p/php-snappy/)|
| [`Tar`](../docs/classes/Zend/Filter/Compress/Tar.md) | Compression adapter for Tar|
| [`Zip`](../docs/classes/Zend/Filter/Compress/Zip.md) | Compression adapter for zip|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`CompressionAlgorithmInterface`](../docs/classes/Zend/Filter/Compress/CompressionAlgorithmInterface.md) | Compression interface|

### \Zend\Filter\Encrypt

#### Classes

| Class | Description |
|-------|-------------|
| [`BlockCipher`](../docs/classes/Zend/Filter/Encrypt/BlockCipher.md) | Encryption adapter for Zend\Crypt\BlockCipher|
| [`Openssl`](../docs/classes/Zend/Filter/Encrypt/Openssl.md) | Encryption adapter for openssl|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`EncryptionAlgorithmInterface`](../docs/classes/Zend/Filter/Encrypt/EncryptionAlgorithmInterface.md) | Encryption interface|

### \Zend\Filter\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`BadMethodCallException`](../docs/classes/Zend/Filter/Exception/BadMethodCallException.md) | |
| [`DomainException`](../docs/classes/Zend/Filter/Exception/DomainException.md) | |
| [`ExtensionNotLoadedException`](../docs/classes/Zend/Filter/Exception/ExtensionNotLoadedException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/Filter/Exception/InvalidArgumentException.md) | |
| [`RuntimeException`](../docs/classes/Zend/Filter/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Filter/Exception/ExceptionInterface.md) | |

### \Zend\Filter\File

#### Classes

| Class | Description |
|-------|-------------|
| [`Decrypt`](../docs/classes/Zend/Filter/File/Decrypt.md) | Decrypts a given file and stores the decrypted file content|
| [`Encrypt`](../docs/classes/Zend/Filter/File/Encrypt.md) | Encrypts a given file and stores the encrypted file content|
| [`LowerCase`](../docs/classes/Zend/Filter/File/LowerCase.md) | |
| [`Rename`](../docs/classes/Zend/Filter/File/Rename.md) | |
| [`RenameUpload`](../docs/classes/Zend/Filter/File/RenameUpload.md) | |
| [`UpperCase`](../docs/classes/Zend/Filter/File/UpperCase.md) | |

### \Zend\Filter\Word

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractSeparator`](../docs/classes/Zend/Filter/Word/AbstractSeparator.md) | |
| [`CamelCaseToDash`](../docs/classes/Zend/Filter/Word/CamelCaseToDash.md) | |
| [`CamelCaseToSeparator`](../docs/classes/Zend/Filter/Word/CamelCaseToSeparator.md) | |
| [`CamelCaseToUnderscore`](../docs/classes/Zend/Filter/Word/CamelCaseToUnderscore.md) | |
| [`DashToCamelCase`](../docs/classes/Zend/Filter/Word/DashToCamelCase.md) | |
| [`DashToSeparator`](../docs/classes/Zend/Filter/Word/DashToSeparator.md) | |
| [`DashToUnderscore`](../docs/classes/Zend/Filter/Word/DashToUnderscore.md) | |
| [`SeparatorToCamelCase`](../docs/classes/Zend/Filter/Word/SeparatorToCamelCase.md) | |
| [`SeparatorToDash`](../docs/classes/Zend/Filter/Word/SeparatorToDash.md) | |
| [`SeparatorToSeparator`](../docs/classes/Zend/Filter/Word/SeparatorToSeparator.md) | |
| [`UnderscoreToCamelCase`](../docs/classes/Zend/Filter/Word/UnderscoreToCamelCase.md) | |
| [`UnderscoreToDash`](../docs/classes/Zend/Filter/Word/UnderscoreToDash.md) | |
| [`UnderscoreToSeparator`](../docs/classes/Zend/Filter/Word/UnderscoreToSeparator.md) | |
| [`UnderscoreToStudlyCase`](../docs/classes/Zend/Filter/Word/UnderscoreToStudlyCase.md) | |

### \Zend\Filter\Word\Service

#### Classes

| Class | Description |
|-------|-------------|
| [`SeparatorToSeparatorFactory`](../docs/classes/Zend/Filter/Word/Service/SeparatorToSeparatorFactory.md) | |

### \Zend\Hydrator

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractHydrator`](../docs/classes/Zend/Hydrator/AbstractHydrator.md) | |
| [`ArraySerializable`](../docs/classes/Zend/Hydrator/ArraySerializable.md) | |
| [`ClassMethods`](../docs/classes/Zend/Hydrator/ClassMethods.md) | |
| [`DelegatingHydrator`](../docs/classes/Zend/Hydrator/DelegatingHydrator.md) | |
| [`DelegatingHydratorFactory`](../docs/classes/Zend/Hydrator/DelegatingHydratorFactory.md) | |
| [`HydratorPluginManager`](../docs/classes/Zend/Hydrator/HydratorPluginManager.md) | Plugin manager implementation for hydrators.|
| [`ObjectProperty`](../docs/classes/Zend/Hydrator/ObjectProperty.md) | |
| [`Reflection`](../docs/classes/Zend/Hydrator/Reflection.md) | |

#### Traits

| Trait | Description |
|-------|-------------|
| [`HydratorAwareTrait`](../docs/classes/Zend/Hydrator/HydratorAwareTrait.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExtractionInterface`](../docs/classes/Zend/Hydrator/ExtractionInterface.md) | |
| [`FilterEnabledInterface`](../docs/classes/Zend/Hydrator/FilterEnabledInterface.md) | |
| [`HydrationInterface`](../docs/classes/Zend/Hydrator/HydrationInterface.md) | |
| [`HydratorAwareInterface`](../docs/classes/Zend/Hydrator/HydratorAwareInterface.md) | |
| [`HydratorInterface`](../docs/classes/Zend/Hydrator/HydratorInterface.md) | |
| [`HydratorOptionsInterface`](../docs/classes/Zend/Hydrator/HydratorOptionsInterface.md) | |
| [`NamingStrategyEnabledInterface`](../docs/classes/Zend/Hydrator/NamingStrategyEnabledInterface.md) | |
| [`StrategyEnabledInterface`](../docs/classes/Zend/Hydrator/StrategyEnabledInterface.md) | |

### \Zend\Hydrator\Aggregate

#### Classes

| Class | Description |
|-------|-------------|
| [`AggregateHydrator`](../docs/classes/Zend/Hydrator/Aggregate/AggregateHydrator.md) | Aggregate hydrator that composes multiple hydrators via events|
| [`ExtractEvent`](../docs/classes/Zend/Hydrator/Aggregate/ExtractEvent.md) | Event triggered when the {@see AggregateHydrator} extracts<br />data from an object|
| [`HydrateEvent`](../docs/classes/Zend/Hydrator/Aggregate/HydrateEvent.md) | Event triggered when the {@see AggregateHydrator} hydrates<br />data into an object|
| [`HydratorListener`](../docs/classes/Zend/Hydrator/Aggregate/HydratorListener.md) | Aggregate listener wrapping around a hydrator.|

### \Zend\Hydrator\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`BadMethodCallException`](../docs/classes/Zend/Hydrator/Exception/BadMethodCallException.md) | Bad method call exception|
| [`DomainException`](../docs/classes/Zend/Hydrator/Exception/DomainException.md) | Domain exception|
| [`ExtensionNotLoadedException`](../docs/classes/Zend/Hydrator/Exception/ExtensionNotLoadedException.md) | Extension not loaded exception|
| [`InvalidArgumentException`](../docs/classes/Zend/Hydrator/Exception/InvalidArgumentException.md) | Invalid Argument Exception|
| [`InvalidCallbackException`](../docs/classes/Zend/Hydrator/Exception/InvalidCallbackException.md) | Invalid callback exception|
| [`LogicException`](../docs/classes/Zend/Hydrator/Exception/LogicException.md) | Logic exception|
| [`RuntimeException`](../docs/classes/Zend/Hydrator/Exception/RuntimeException.md) | Runtime exception|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Hydrator/Exception/ExceptionInterface.md) | Exception marker interface|

### \Zend\Hydrator\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`FilterComposite`](../docs/classes/Zend/Hydrator/Filter/FilterComposite.md) | |
| [`GetFilter`](../docs/classes/Zend/Hydrator/Filter/GetFilter.md) | |
| [`HasFilter`](../docs/classes/Zend/Hydrator/Filter/HasFilter.md) | |
| [`IsFilter`](../docs/classes/Zend/Hydrator/Filter/IsFilter.md) | |
| [`MethodMatchFilter`](../docs/classes/Zend/Hydrator/Filter/MethodMatchFilter.md) | |
| [`NumberOfParameterFilter`](../docs/classes/Zend/Hydrator/Filter/NumberOfParameterFilter.md) | |
| [`OptionalParametersFilter`](../docs/classes/Zend/Hydrator/Filter/OptionalParametersFilter.md) | Filter that includes methods which have no parameters or only optional parameters|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FilterInterface`](../docs/classes/Zend/Hydrator/Filter/FilterInterface.md) | |
| [`FilterProviderInterface`](../docs/classes/Zend/Hydrator/Filter/FilterProviderInterface.md) | |

### \Zend\Hydrator\Iterator

#### Classes

| Class | Description |
|-------|-------------|
| [`HydratingArrayIterator`](../docs/classes/Zend/Hydrator/Iterator/HydratingArrayIterator.md) | |
| [`HydratingIteratorIterator`](../docs/classes/Zend/Hydrator/Iterator/HydratingIteratorIterator.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`HydratingIteratorInterface`](../docs/classes/Zend/Hydrator/Iterator/HydratingIteratorInterface.md) | |

### \Zend\Hydrator\NamingStrategy

#### Classes

| Class | Description |
|-------|-------------|
| [`ArrayMapNamingStrategy`](../docs/classes/Zend/Hydrator/NamingStrategy/ArrayMapNamingStrategy.md) | |
| [`CompositeNamingStrategy`](../docs/classes/Zend/Hydrator/NamingStrategy/CompositeNamingStrategy.md) | |
| [`IdentityNamingStrategy`](../docs/classes/Zend/Hydrator/NamingStrategy/IdentityNamingStrategy.md) | |
| [`MapNamingStrategy`](../docs/classes/Zend/Hydrator/NamingStrategy/MapNamingStrategy.md) | |
| [`UnderscoreNamingStrategy`](../docs/classes/Zend/Hydrator/NamingStrategy/UnderscoreNamingStrategy.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`NamingStrategyInterface`](../docs/classes/Zend/Hydrator/NamingStrategy/NamingStrategyInterface.md) | Allow property extraction / hydration for hydrator|

### \Zend\Hydrator\Strategy

#### Classes

| Class | Description |
|-------|-------------|
| [`BooleanStrategy`](../docs/classes/Zend/Hydrator/Strategy/BooleanStrategy.md) | This Strategy extracts and hydrates int and string values to Boolean values|
| [`ClosureStrategy`](../docs/classes/Zend/Hydrator/Strategy/ClosureStrategy.md) | |
| [`DateTimeFormatterStrategy`](../docs/classes/Zend/Hydrator/Strategy/DateTimeFormatterStrategy.md) | |
| [`DefaultStrategy`](../docs/classes/Zend/Hydrator/Strategy/DefaultStrategy.md) | |
| [`ExplodeStrategy`](../docs/classes/Zend/Hydrator/Strategy/ExplodeStrategy.md) | |
| [`SerializableStrategy`](../docs/classes/Zend/Hydrator/Strategy/SerializableStrategy.md) | |
| [`StrategyChain`](../docs/classes/Zend/Hydrator/Strategy/StrategyChain.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`StrategyInterface`](../docs/classes/Zend/Hydrator/Strategy/StrategyInterface.md) | |

### \Zend\Hydrator\Strategy\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`InvalidArgumentException`](../docs/classes/Zend/Hydrator/Strategy/Exception/InvalidArgumentException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Hydrator/Strategy/Exception/ExceptionInterface.md) | |

### \Zend\I18n\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`ExtensionNotLoadedException`](../docs/classes/Zend/I18n/Exception/ExtensionNotLoadedException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/I18n/Exception/InvalidArgumentException.md) | |
| [`OutOfBoundsException`](../docs/classes/Zend/I18n/Exception/OutOfBoundsException.md) | |
| [`ParseException`](../docs/classes/Zend/I18n/Exception/ParseException.md) | |
| [`RangeException`](../docs/classes/Zend/I18n/Exception/RangeException.md) | |
| [`RuntimeException`](../docs/classes/Zend/I18n/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/I18n/Exception/ExceptionInterface.md) | |

### \Zend\I18n\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractLocale`](../docs/classes/Zend/I18n/Filter/AbstractLocale.md) | |
| [`Alnum`](../docs/classes/Zend/I18n/Filter/Alnum.md) | |
| [`Alpha`](../docs/classes/Zend/I18n/Filter/Alpha.md) | |
| [`NumberFormat`](../docs/classes/Zend/I18n/Filter/NumberFormat.md) | |
| [`NumberParse`](../docs/classes/Zend/I18n/Filter/NumberParse.md) | |

### \Zend\I18n\Translator

#### Classes

| Class | Description |
|-------|-------------|
| [`LoaderPluginManager`](../docs/classes/Zend/I18n/Translator/LoaderPluginManager.md) | Plugin manager implementation for translation loaders.|
| [`TextDomain`](../docs/classes/Zend/I18n/Translator/TextDomain.md) | Text domain.|
| [`Translator`](../docs/classes/Zend/I18n/Translator/Translator.md) | Translator.|
| [`TranslatorServiceFactory`](../docs/classes/Zend/I18n/Translator/TranslatorServiceFactory.md) | Translator.|

#### Traits

| Trait | Description |
|-------|-------------|
| [`TranslatorAwareTrait`](../docs/classes/Zend/I18n/Translator/TranslatorAwareTrait.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`TranslatorAwareInterface`](../docs/classes/Zend/I18n/Translator/TranslatorAwareInterface.md) | |
| [`TranslatorInterface`](../docs/classes/Zend/I18n/Translator/TranslatorInterface.md) | Translator interface.|

### \Zend\I18n\Translator\Loader

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractFileLoader`](../docs/classes/Zend/I18n/Translator/Loader/AbstractFileLoader.md) | Abstract file loader implementation; provides facilities around resolving<br />files via the include_path.|
| [`Gettext`](../docs/classes/Zend/I18n/Translator/Loader/Gettext.md) | Gettext loader.|
| [`Ini`](../docs/classes/Zend/I18n/Translator/Loader/Ini.md) | PHP INI format loader.|
| [`PhpArray`](../docs/classes/Zend/I18n/Translator/Loader/PhpArray.md) | PHP array loader.|
| [`PhpMemoryArray`](../docs/classes/Zend/I18n/Translator/Loader/PhpMemoryArray.md) | PHP Memory array loader.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FileLoaderInterface`](../docs/classes/Zend/I18n/Translator/Loader/FileLoaderInterface.md) | File loader interface.|
| [`RemoteLoaderInterface`](../docs/classes/Zend/I18n/Translator/Loader/RemoteLoaderInterface.md) | Remote loader interface.|

### \Zend\I18n\Translator\Plural

#### Classes

| Class | Description |
|-------|-------------|
| [`Parser`](../docs/classes/Zend/I18n/Translator/Plural/Parser.md) | Plural rule parser.|
| [`Rule`](../docs/classes/Zend/I18n/Translator/Plural/Rule.md) | Plural rule evaluator.|
| [`Symbol`](../docs/classes/Zend/I18n/Translator/Plural/Symbol.md) | Parser symbol.|

### \Zend\I18n\Validator

#### Classes

| Class | Description |
|-------|-------------|
| [`Alnum`](../docs/classes/Zend/I18n/Validator/Alnum.md) | |
| [`Alpha`](../docs/classes/Zend/I18n/Validator/Alpha.md) | |
| [`DateTime`](../docs/classes/Zend/I18n/Validator/DateTime.md) | |
| [`Float`](../docs/classes/Zend/I18n/Validator/Float.md) | Stub class for backwards compatibility.|
| [`Int`](../docs/classes/Zend/I18n/Validator/Int.md) | Stub class for backwards compatibility.|
| [`IsFloat`](../docs/classes/Zend/I18n/Validator/IsFloat.md) | |
| [`IsInt`](../docs/classes/Zend/I18n/Validator/IsInt.md) | |
| [`PhoneNumber`](../docs/classes/Zend/I18n/Validator/PhoneNumber.md) | |
| [`PostCode`](../docs/classes/Zend/I18n/Validator/PostCode.md) | |

### \Zend\I18n\View

#### Classes

| Class | Description |
|-------|-------------|
| [`HelperConfig`](../docs/classes/Zend/I18n/View/HelperConfig.md) | Service manager configuration for i18n view helpers.|

### \Zend\I18n\View\Helper

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractTranslatorHelper`](../docs/classes/Zend/I18n/View/Helper/AbstractTranslatorHelper.md) | |
| [`CurrencyFormat`](../docs/classes/Zend/I18n/View/Helper/CurrencyFormat.md) | View helper for formatting currency.|
| [`DateFormat`](../docs/classes/Zend/I18n/View/Helper/DateFormat.md) | View helper for formatting dates.|
| [`NumberFormat`](../docs/classes/Zend/I18n/View/Helper/NumberFormat.md) | View helper for formatting dates.|
| [`Plural`](../docs/classes/Zend/I18n/View/Helper/Plural.md) | Helper for rendering text based on a count number (like the I18n plural translation helper, but when translation<br />is not needed).|
| [`Translate`](../docs/classes/Zend/I18n/View/Helper/Translate.md) | View helper for translating messages.|
| [`TranslatePlural`](../docs/classes/Zend/I18n/View/Helper/TranslatePlural.md) | View helper for translating plural messages.|

### \Zend\Json

#### Classes

| Class | Description |
|-------|-------------|
| [`Decoder`](../docs/classes/Zend/Json/Decoder.md) | Decode JSON encoded string to PHP variable constructs|
| [`Encoder`](../docs/classes/Zend/Json/Encoder.md) | Encode PHP constructs to JSON|
| [`Expr`](../docs/classes/Zend/Json/Expr.md) | Class for Zend\Json\Json encode method.|
| [`Json`](../docs/classes/Zend/Json/Json.md) | Class for encoding to and decoding from JSON.|

### \Zend\Json\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`BadMethodCallException`](../docs/classes/Zend/Json/Exception/BadMethodCallException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/Json/Exception/InvalidArgumentException.md) | |
| [`RecursionException`](../docs/classes/Zend/Json/Exception/RecursionException.md) | |
| [`RuntimeException`](../docs/classes/Zend/Json/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Json/Exception/ExceptionInterface.md) | |

### \Zend\Json\Server

#### Classes

| Class | Description |
|-------|-------------|
| [`Cache`](../docs/classes/Zend/Json/Server/Cache.md) | Zend\Json\Server\Cache: cache Zend\Json\Server\Server server definition and SMD|
| [`Client`](../docs/classes/Zend/Json/Server/Client.md) | |
| [`Error`](../docs/classes/Zend/Json/Server/Error.md) | |
| [`Request`](../docs/classes/Zend/Json/Server/Request.md) | |
| [`Response`](../docs/classes/Zend/Json/Server/Response.md) | |
| [`Server`](../docs/classes/Zend/Json/Server/Server.md) | |
| [`Smd`](../docs/classes/Zend/Json/Server/Smd.md) | |

### \Zend\Json\Server\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`ErrorException`](../docs/classes/Zend/Json/Server/Exception/ErrorException.md) | Thrown by Zend\Json\Server\Client when a JSON-RPC fault response is returned.|
| [`HttpException`](../docs/classes/Zend/Json/Server/Exception/HttpException.md) | Thrown by Zend\Json\Server\Client when an HTTP error occurs during an<br />JSON-RPC method call.|
| [`InvalidArgumentException`](../docs/classes/Zend/Json/Server/Exception/InvalidArgumentException.md) | |
| [`RuntimeException`](../docs/classes/Zend/Json/Server/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Json/Server/Exception/ExceptionInterface.md) | |

### \Zend\Json\Server\Request

#### Classes

| Class | Description |
|-------|-------------|
| [`Http`](../docs/classes/Zend/Json/Server/Request/Http.md) | |

### \Zend\Json\Server\Response

#### Classes

| Class | Description |
|-------|-------------|
| [`Http`](../docs/classes/Zend/Json/Server/Response/Http.md) | |

### \Zend\Json\Server\Smd

#### Classes

| Class | Description |
|-------|-------------|
| [`Service`](../docs/classes/Zend/Json/Server/Smd/Service.md) | Create Service Mapping Description for a method|

### \Zend\Math

#### Classes

| Class | Description |
|-------|-------------|
| [`Rand`](../docs/classes/Zend/Math/Rand.md) | Pseudorandom number generator (PRNG)|

### \Zend\Math\BigInteger

#### Classes

| Class | Description |
|-------|-------------|
| [`AdapterPluginManager`](../docs/classes/Zend/Math/BigInteger/AdapterPluginManager.md) | Plugin manager implementation for BigInteger adapters.|
| [`BigInteger`](../docs/classes/Zend/Math/BigInteger/BigInteger.md) | |

### \Zend\Math\BigInteger\Adapter

#### Classes

| Class | Description |
|-------|-------------|
| [`Bcmath`](../docs/classes/Zend/Math/BigInteger/Adapter/Bcmath.md) | Bcmath extension adapter|
| [`Gmp`](../docs/classes/Zend/Math/BigInteger/Adapter/Gmp.md) | GMP extension adapter|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`AdapterInterface`](../docs/classes/Zend/Math/BigInteger/Adapter/AdapterInterface.md) | |

### \Zend\Math\BigInteger\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`DivisionByZeroException`](../docs/classes/Zend/Math/BigInteger/Exception/DivisionByZeroException.md) | Division by zero exception|
| [`InvalidArgumentException`](../docs/classes/Zend/Math/BigInteger/Exception/InvalidArgumentException.md) | Invalid argument exception|
| [`RuntimeException`](../docs/classes/Zend/Math/BigInteger/Exception/RuntimeException.md) | Runtime exception|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Math/BigInteger/Exception/ExceptionInterface.md) | Invalid argument exception|

### \Zend\Math\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`DomainException`](../docs/classes/Zend/Math/Exception/DomainException.md) | Invalid argument exception|
| [`InvalidArgumentException`](../docs/classes/Zend/Math/Exception/InvalidArgumentException.md) | Invalid argument exception|
| [`RuntimeException`](../docs/classes/Zend/Math/Exception/RuntimeException.md) | Runtime argument exception|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Math/Exception/ExceptionInterface.md) | |

### \Zend\Math\Source

#### Classes

| Class | Description |
|-------|-------------|
| [`HashTiming`](../docs/classes/Zend/Math/Source/HashTiming.md) | Author:<br />George Argyros &lt;argyros.george@gmail.com&gt;|

### \Zend\Serializer

#### Classes

| Class | Description |
|-------|-------------|
| [`AdapterPluginManager`](../docs/classes/Zend/Serializer/AdapterPluginManager.md) | Plugin manager implementation for serializer adapters.|
| [`Serializer`](../docs/classes/Zend/Serializer/Serializer.md) | |

### \Zend\Serializer\Adapter

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractAdapter`](../docs/classes/Zend/Serializer/Adapter/AbstractAdapter.md) | |
| [`AdapterOptions`](../docs/classes/Zend/Serializer/Adapter/AdapterOptions.md) | |
| [`IgBinary`](../docs/classes/Zend/Serializer/Adapter/IgBinary.md) | |
| [`Json`](../docs/classes/Zend/Serializer/Adapter/Json.md) | |
| [`JsonOptions`](../docs/classes/Zend/Serializer/Adapter/JsonOptions.md) | |
| [`MsgPack`](../docs/classes/Zend/Serializer/Adapter/MsgPack.md) | |
| [`PhpCode`](../docs/classes/Zend/Serializer/Adapter/PhpCode.md) | |
| [`PhpSerialize`](../docs/classes/Zend/Serializer/Adapter/PhpSerialize.md) | |
| [`PythonPickle`](../docs/classes/Zend/Serializer/Adapter/PythonPickle.md) | |
| [`PythonPickleOptions`](../docs/classes/Zend/Serializer/Adapter/PythonPickleOptions.md) | |
| [`Wddx`](../docs/classes/Zend/Serializer/Adapter/Wddx.md) | |
| [`WddxOptions`](../docs/classes/Zend/Serializer/Adapter/WddxOptions.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`AdapterInterface`](../docs/classes/Zend/Serializer/Adapter/AdapterInterface.md) | |

### \Zend\Serializer\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`ExtensionNotLoadedException`](../docs/classes/Zend/Serializer/Exception/ExtensionNotLoadedException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/Serializer/Exception/InvalidArgumentException.md) | |
| [`RuntimeException`](../docs/classes/Zend/Serializer/Exception/RuntimeException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Serializer/Exception/ExceptionInterface.md) | |

### \Zend\ServiceManager

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractPluginManager`](../docs/classes/Zend/ServiceManager/AbstractPluginManager.md) | ServiceManager implementation for managing plugins|
| [`Config`](../docs/classes/Zend/ServiceManager/Config.md) | |
| [`ServiceManager`](../docs/classes/Zend/ServiceManager/ServiceManager.md) | |

#### Traits

| Trait | Description |
|-------|-------------|
| [`MutableCreationOptionsTrait`](../docs/classes/Zend/ServiceManager/MutableCreationOptionsTrait.md) | Trait for MutableCreationOptions Factories|
| [`ServiceLocatorAwareTrait`](../docs/classes/Zend/ServiceManager/ServiceLocatorAwareTrait.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`AbstractFactoryInterface`](../docs/classes/Zend/ServiceManager/AbstractFactoryInterface.md) | |
| [`ConfigInterface`](../docs/classes/Zend/ServiceManager/ConfigInterface.md) | |
| [`DelegatorFactoryInterface`](../docs/classes/Zend/ServiceManager/DelegatorFactoryInterface.md) | Interface for factories that can create delegates for services|
| [`FactoryInterface`](../docs/classes/Zend/ServiceManager/FactoryInterface.md) | |
| [`InitializerInterface`](../docs/classes/Zend/ServiceManager/InitializerInterface.md) | |
| [`MutableCreationOptionsInterface`](../docs/classes/Zend/ServiceManager/MutableCreationOptionsInterface.md) | |
| [`ServiceLocatorAwareInterface`](../docs/classes/Zend/ServiceManager/ServiceLocatorAwareInterface.md) | |
| [`ServiceLocatorInterface`](../docs/classes/Zend/ServiceManager/ServiceLocatorInterface.md) | Service locator interface|
| [`ServiceManagerAwareInterface`](../docs/classes/Zend/ServiceManager/ServiceManagerAwareInterface.md) | |

### \Zend\ServiceManager\Di

#### Classes

| Class | Description |
|-------|-------------|
| [`DiAbstractServiceFactory`](../docs/classes/Zend/ServiceManager/Di/DiAbstractServiceFactory.md) | |
| [`DiInstanceManagerProxy`](../docs/classes/Zend/ServiceManager/Di/DiInstanceManagerProxy.md) | |
| [`DiServiceFactory`](../docs/classes/Zend/ServiceManager/Di/DiServiceFactory.md) | |
| [`DiServiceInitializer`](../docs/classes/Zend/ServiceManager/Di/DiServiceInitializer.md) | |

### \Zend\ServiceManager\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`CircularDependencyFoundException`](../docs/classes/Zend/ServiceManager/Exception/CircularDependencyFoundException.md) | |
| [`CircularReferenceException`](../docs/classes/Zend/ServiceManager/Exception/CircularReferenceException.md) | |
| [`InvalidArgumentException`](../docs/classes/Zend/ServiceManager/Exception/InvalidArgumentException.md) | |
| [`InvalidServiceNameException`](../docs/classes/Zend/ServiceManager/Exception/InvalidServiceNameException.md) | |
| [`RuntimeException`](../docs/classes/Zend/ServiceManager/Exception/RuntimeException.md) | |
| [`ServiceLocatorUsageException`](../docs/classes/Zend/ServiceManager/Exception/ServiceLocatorUsageException.md) | |
| [`ServiceNotCreatedException`](../docs/classes/Zend/ServiceManager/Exception/ServiceNotCreatedException.md) | |
| [`ServiceNotFoundException`](../docs/classes/Zend/ServiceManager/Exception/ServiceNotFoundException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/ServiceManager/Exception/ExceptionInterface.md) | |

### \Zend\ServiceManager\Proxy

#### Classes

| Class | Description |
|-------|-------------|
| [`LazyServiceFactory`](../docs/classes/Zend/ServiceManager/Proxy/LazyServiceFactory.md) | Delegator factory responsible of instantiating lazy loading value holder proxies of<br />given services at runtime|
| [`LazyServiceFactoryFactory`](../docs/classes/Zend/ServiceManager/Proxy/LazyServiceFactoryFactory.md) | Service factory responsible of instantiating {@see \Zend\ServiceManager\Proxy\LazyServiceFactory}<br />and configuring it starting from application configuration|

### \Zend\Stdlib

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractOptions`](../docs/classes/Zend/Stdlib/AbstractOptions.md) | |
| [`ArrayObject`](../docs/classes/Zend/Stdlib/ArrayObject.md) | Custom framework ArrayObject implementation|
| [`ArrayStack`](../docs/classes/Zend/Stdlib/ArrayStack.md) | ArrayObject that acts as a stack with regards to iteration|
| [`ArrayUtils`](../docs/classes/Zend/Stdlib/ArrayUtils.md) | Utility class for testing and manipulation of PHP arrays.|
| [`CallbackHandler`](../docs/classes/Zend/Stdlib/CallbackHandler.md) | CallbackHandler|
| [`DateTime`](../docs/classes/Zend/Stdlib/DateTime.md) | DateTime|
| [`ErrorHandler`](../docs/classes/Zend/Stdlib/ErrorHandler.md) | ErrorHandler that can be used to catch internal PHP errors<br />and convert to an ErrorException instance.|
| [`FastPriorityQueue`](../docs/classes/Zend/Stdlib/FastPriorityQueue.md) | This is an efficient implementation of an integer priority queue in PHP|
| [`Glob`](../docs/classes/Zend/Stdlib/Glob.md) | Wrapper for glob with fallback if GLOB_BRACE is not available.|
| [`Message`](../docs/classes/Zend/Stdlib/Message.md) | |
| [`Parameters`](../docs/classes/Zend/Stdlib/Parameters.md) | |
| [`PriorityList`](../docs/classes/Zend/Stdlib/PriorityList.md) | |
| [`PriorityQueue`](../docs/classes/Zend/Stdlib/PriorityQueue.md) | Re-usable, serializable priority queue implementation|
| [`Request`](../docs/classes/Zend/Stdlib/Request.md) | |
| [`Response`](../docs/classes/Zend/Stdlib/Response.md) | |
| [`SplPriorityQueue`](../docs/classes/Zend/Stdlib/SplPriorityQueue.md) | Serializable version of SplPriorityQueue|
| [`SplQueue`](../docs/classes/Zend/Stdlib/SplQueue.md) | Serializable version of SplQueue|
| [`SplStack`](../docs/classes/Zend/Stdlib/SplStack.md) | Serializable version of SplStack|
| [`StringUtils`](../docs/classes/Zend/Stdlib/StringUtils.md) | Utility class for handling strings of different character encodings<br />using available PHP extensions.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ArraySerializableInterface`](../docs/classes/Zend/Stdlib/ArraySerializableInterface.md) | |
| [`DispatchableInterface`](../docs/classes/Zend/Stdlib/DispatchableInterface.md) | |
| [`InitializableInterface`](../docs/classes/Zend/Stdlib/InitializableInterface.md) | Interface to allow objects to have initialization logic|
| [`JsonSerializable`](../docs/classes/Zend/Stdlib/JsonSerializable.md) | |
| [`MessageInterface`](../docs/classes/Zend/Stdlib/MessageInterface.md) | |
| [`ParameterObjectInterface`](../docs/classes/Zend/Stdlib/ParameterObjectInterface.md) | |
| [`ParametersInterface`](../docs/classes/Zend/Stdlib/ParametersInterface.md) | |
| [`RequestInterface`](../docs/classes/Zend/Stdlib/RequestInterface.md) | |
| [`ResponseInterface`](../docs/classes/Zend/Stdlib/ResponseInterface.md) | |

### \Zend\Stdlib\ArrayUtils

#### Classes

| Class | Description |
|-------|-------------|
| [`MergeRemoveKey`](../docs/classes/Zend/Stdlib/ArrayUtils/MergeRemoveKey.md) | |
| [`MergeReplaceKey`](../docs/classes/Zend/Stdlib/ArrayUtils/MergeReplaceKey.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`MergeReplaceKeyInterface`](../docs/classes/Zend/Stdlib/ArrayUtils/MergeReplaceKeyInterface.md) | Marker interface: can be used to replace keys completely in {@see ArrayUtils::merge()} operations|

### \Zend\Stdlib\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`BadMethodCallException`](../docs/classes/Zend/Stdlib/Exception/BadMethodCallException.md) | Bad method call exception|
| [`DomainException`](../docs/classes/Zend/Stdlib/Exception/DomainException.md) | Domain exception|
| [`ExtensionNotLoadedException`](../docs/classes/Zend/Stdlib/Exception/ExtensionNotLoadedException.md) | Extension not loaded exception|
| [`InvalidArgumentException`](../docs/classes/Zend/Stdlib/Exception/InvalidArgumentException.md) | Invalid Argument Exception|
| [`InvalidCallbackException`](../docs/classes/Zend/Stdlib/Exception/InvalidCallbackException.md) | Invalid callback exception|
| [`LogicException`](../docs/classes/Zend/Stdlib/Exception/LogicException.md) | Logic exception|
| [`RuntimeException`](../docs/classes/Zend/Stdlib/Exception/RuntimeException.md) | Runtime exception|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Stdlib/Exception/ExceptionInterface.md) | Exception marker interface|

### \Zend\Stdlib\Extractor

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExtractionInterface`](../docs/classes/Zend/Stdlib/Extractor/ExtractionInterface.md) | |

### \Zend\Stdlib\Guard

#### Classes

| Class | Description |
|-------|-------------|
| [`GuardUtils`](../docs/classes/Zend/Stdlib/Guard/GuardUtils.md) | Static guard helper class|

#### Traits

| Trait | Description |
|-------|-------------|
| [`AllGuardsTrait`](../docs/classes/Zend/Stdlib/Guard/AllGuardsTrait.md) | An aggregate for all guard traits|
| [`ArrayOrTraversableGuardTrait`](../docs/classes/Zend/Stdlib/Guard/ArrayOrTraversableGuardTrait.md) | Provide a guard method for array or Traversable data|
| [`EmptyGuardTrait`](../docs/classes/Zend/Stdlib/Guard/EmptyGuardTrait.md) | Provide a guard method against empty data|
| [`NullGuardTrait`](../docs/classes/Zend/Stdlib/Guard/NullGuardTrait.md) | Provide a guard method against null data|

### \Zend\Stdlib\Hydrator

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractHydrator`](../docs/classes/Zend/Stdlib/Hydrator/AbstractHydrator.md) | |
| [`ArraySerializable`](../docs/classes/Zend/Stdlib/Hydrator/ArraySerializable.md) | |
| [`ClassMethods`](../docs/classes/Zend/Stdlib/Hydrator/ClassMethods.md) | |
| [`DelegatingHydrator`](../docs/classes/Zend/Stdlib/Hydrator/DelegatingHydrator.md) | |
| [`DelegatingHydratorFactory`](../docs/classes/Zend/Stdlib/Hydrator/DelegatingHydratorFactory.md) | |
| [`HydratorPluginManager`](../docs/classes/Zend/Stdlib/Hydrator/HydratorPluginManager.md) | Plugin manager implementation for hydrators.|
| [`ObjectProperty`](../docs/classes/Zend/Stdlib/Hydrator/ObjectProperty.md) | |
| [`Reflection`](../docs/classes/Zend/Stdlib/Hydrator/Reflection.md) | |

#### Traits

| Trait | Description |
|-------|-------------|
| [`HydratorAwareTrait`](../docs/classes/Zend/Stdlib/Hydrator/HydratorAwareTrait.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FilterEnabledInterface`](../docs/classes/Zend/Stdlib/Hydrator/FilterEnabledInterface.md) | |
| [`HydrationInterface`](../docs/classes/Zend/Stdlib/Hydrator/HydrationInterface.md) | |
| [`HydratorAwareInterface`](../docs/classes/Zend/Stdlib/Hydrator/HydratorAwareInterface.md) | |
| [`HydratorInterface`](../docs/classes/Zend/Stdlib/Hydrator/HydratorInterface.md) | |
| [`HydratorOptionsInterface`](../docs/classes/Zend/Stdlib/Hydrator/HydratorOptionsInterface.md) | |
| [`NamingStrategyEnabledInterface`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategyEnabledInterface.md) | |
| [`StrategyEnabledInterface`](../docs/classes/Zend/Stdlib/Hydrator/StrategyEnabledInterface.md) | |

### \Zend\Stdlib\Hydrator\Aggregate

#### Classes

| Class | Description |
|-------|-------------|
| [`AggregateHydrator`](../docs/classes/Zend/Stdlib/Hydrator/Aggregate/AggregateHydrator.md) | Aggregate hydrator that composes multiple hydrators via events|
| [`ExtractEvent`](../docs/classes/Zend/Stdlib/Hydrator/Aggregate/ExtractEvent.md) | Event triggered when the {@see \Zend\Stdlib\Hydrator\Aggregate\AggregateHydrator} extracts<br />data from an object|
| [`HydrateEvent`](../docs/classes/Zend/Stdlib/Hydrator/Aggregate/HydrateEvent.md) | Event triggered when the {@see \Zend\Stdlib\Hydrator\Aggregate\AggregateHydrator} hydrates<br />data into an object|
| [`HydratorListener`](../docs/classes/Zend/Stdlib/Hydrator/Aggregate/HydratorListener.md) | Aggregate listener wrapping around a hydrator. Listens<br />to {@see \Zend\Stdlib\Hydrator\Aggregate::EVENT_HYDRATE} and<br />{@see \Zend\Stdlib\Hydrator\Aggregate::EVENT_EXTRACT}|

### \Zend\Stdlib\Hydrator\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`FilterComposite`](../docs/classes/Zend/Stdlib/Hydrator/Filter/FilterComposite.md) | |
| [`GetFilter`](../docs/classes/Zend/Stdlib/Hydrator/Filter/GetFilter.md) | |
| [`HasFilter`](../docs/classes/Zend/Stdlib/Hydrator/Filter/HasFilter.md) | |
| [`IsFilter`](../docs/classes/Zend/Stdlib/Hydrator/Filter/IsFilter.md) | |
| [`MethodMatchFilter`](../docs/classes/Zend/Stdlib/Hydrator/Filter/MethodMatchFilter.md) | |
| [`NumberOfParameterFilter`](../docs/classes/Zend/Stdlib/Hydrator/Filter/NumberOfParameterFilter.md) | |
| [`OptionalParametersFilter`](../docs/classes/Zend/Stdlib/Hydrator/Filter/OptionalParametersFilter.md) | Filter that includes methods which have no parameters or only optional parameters|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FilterInterface`](../docs/classes/Zend/Stdlib/Hydrator/Filter/FilterInterface.md) | |
| [`FilterProviderInterface`](../docs/classes/Zend/Stdlib/Hydrator/Filter/FilterProviderInterface.md) | |

### \Zend\Stdlib\Hydrator\Iterator

#### Classes

| Class | Description |
|-------|-------------|
| [`HydratingArrayIterator`](../docs/classes/Zend/Stdlib/Hydrator/Iterator/HydratingArrayIterator.md) | |
| [`HydratingIteratorIterator`](../docs/classes/Zend/Stdlib/Hydrator/Iterator/HydratingIteratorIterator.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`HydratingIteratorInterface`](../docs/classes/Zend/Stdlib/Hydrator/Iterator/HydratingIteratorInterface.md) | |

### \Zend\Stdlib\Hydrator\NamingStrategy

#### Classes

| Class | Description |
|-------|-------------|
| [`ArrayMapNamingStrategy`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategy/ArrayMapNamingStrategy.md) | |
| [`CompositeNamingStrategy`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategy/CompositeNamingStrategy.md) | |
| [`IdentityNamingStrategy`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategy/IdentityNamingStrategy.md) | |
| [`MapNamingStrategy`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategy/MapNamingStrategy.md) | |
| [`UnderscoreNamingStrategy`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategy/UnderscoreNamingStrategy.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`NamingStrategyInterface`](../docs/classes/Zend/Stdlib/Hydrator/NamingStrategy/NamingStrategyInterface.md) | Allow property extraction / hydration for hydrator|

### \Zend\Stdlib\Hydrator\Strategy

#### Classes

| Class | Description |
|-------|-------------|
| [`BooleanStrategy`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/BooleanStrategy.md) | This Strategy extracts and hydrates int and string values to Boolean values|
| [`ClosureStrategy`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/ClosureStrategy.md) | |
| [`DateTimeFormatterStrategy`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/DateTimeFormatterStrategy.md) | |
| [`DefaultStrategy`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/DefaultStrategy.md) | |
| [`ExplodeStrategy`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/ExplodeStrategy.md) | |
| [`SerializableStrategy`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/SerializableStrategy.md) | |
| [`StrategyChain`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/StrategyChain.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`StrategyInterface`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/StrategyInterface.md) | |

### \Zend\Stdlib\Hydrator\Strategy\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`InvalidArgumentException`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/Exception/InvalidArgumentException.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExceptionInterface`](../docs/classes/Zend/Stdlib/Hydrator/Strategy/Exception/ExceptionInterface.md) | |

### \Zend\Stdlib\StringWrapper

#### Classes

| Class | Description |
|-------|-------------|
| [`AbstractStringWrapper`](../docs/classes/Zend/Stdlib/StringWrapper/AbstractStringWrapper.md) | |
| [`Iconv`](../docs/classes/Zend/Stdlib/StringWrapper/Iconv.md) | |
| [`Intl`](../docs/classes/Zend/Stdlib/StringWrapper/Intl.md) | |
| [`MbString`](../docs/classes/Zend/Stdlib/StringWrapper/MbString.md) | |
| [`Native`](../docs/classes/Zend/Stdlib/StringWrapper/Native.md) | |

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`StringWrapperInterface`](../docs/classes/Zend/Stdlib/StringWrapper/StringWrapperInterface.md) | |

### \phpDocumentor

#### Classes

| Class | Description |
|-------|-------------|
| [`Application`](../docs/classes/phpDocumentor/Application.md) | Application class for phpDocumentor.|
| [`Bootstrap`](../docs/classes/phpDocumentor/Bootstrap.md) | This class provides a bootstrap for all application who wish to interface with phpDocumentor.|
| [`Configuration`](../docs/classes/phpDocumentor/Configuration.md) | The definition for the configuration of phpDocumentor.|

### \phpDocumentor\Command

#### Classes

| Class | Description |
|-------|-------------|
| [`Command`](../docs/classes/phpDocumentor/Command/Command.md) | Base command for phpDocumentor commands.|

### \phpDocumentor\Command\Helper

#### Classes

| Class | Description |
|-------|-------------|
| [`ConfigurationHelper`](../docs/classes/phpDocumentor/Command/Helper/ConfigurationHelper.md) | Helper is the base class for all helper classes.|
| [`LoggerHelper`](../docs/classes/phpDocumentor/Command/Helper/LoggerHelper.md) | Helper is the base class for all helper classes.|

### \phpDocumentor\Command\Phar

#### Classes

| Class | Description |
|-------|-------------|
| [`UpdateCommand`](../docs/classes/phpDocumentor/Command/Phar/UpdateCommand.md) | Updates phpDocumentor.phar to the latest version.|

### \phpDocumentor\Command\Project

#### Classes

| Class | Description |
|-------|-------------|
| [`RunCommand`](../docs/classes/phpDocumentor/Command/Project/RunCommand.md) | Parse and transform the given directory (-d&amp;#124;-f) to the given location (-t).|

### \phpDocumentor\Compiler

#### Classes

| Class | Description |
|-------|-------------|
| [`Compiler`](../docs/classes/phpDocumentor/Compiler/Compiler.md) | Contains a series of compiler steps in a specific order; ready to be executed during transformation.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`CompilerPassInterface`](../docs/classes/phpDocumentor/Compiler/CompilerPassInterface.md) | Represents a single pass / business rule to be executed by the Compiler.|

### \phpDocumentor\Compiler\Linker

#### Classes

| Class | Description |
|-------|-------------|
| [`Linker`](../docs/classes/phpDocumentor/Compiler/Linker/Linker.md) | The linker contains all rules to replace FQSENs in the ProjectDescriptor with aliases to objects.|

### \phpDocumentor\Compiler\Pass

#### Classes

| Class | Description |
|-------|-------------|
| [`Debug`](../docs/classes/phpDocumentor/Compiler/Pass/Debug.md) | This class is responsible for sending statistical information to the log.|
| [`ElementsIndexBuilder`](../docs/classes/phpDocumentor/Compiler/Pass/ElementsIndexBuilder.md) | This class constructs the index &#039;elements&#039; and populates it with all Structural Elements.|
| [`ExampleTagsEnricher`](../docs/classes/phpDocumentor/Compiler/Pass/ExampleTagsEnricher.md) | This index builder collects all examples from tags and inserts them into the example index.|
| [`MarkerFromTagsExtractor`](../docs/classes/phpDocumentor/Compiler/Pass/MarkerFromTagsExtractor.md) | This index builder collects all markers from tags and inserts them into the marker index.|
| [`NamespaceTreeBuilder`](../docs/classes/phpDocumentor/Compiler/Pass/NamespaceTreeBuilder.md) | Rebuilds the namespace tree from the elements found in files.|
| [`PackageTreeBuilder`](../docs/classes/phpDocumentor/Compiler/Pass/PackageTreeBuilder.md) | Rebuilds the package tree from the elements found in files.|
| [`ResolveInlineLinkAndSeeTags`](../docs/classes/phpDocumentor/Compiler/Pass/ResolveInlineLinkAndSeeTags.md) | This step in the compilation process iterates through all elements and scans their descriptions for an inline `@see`<br />or `@link` tag and resolves them to a markdown link.|

### \phpDocumentor\Configuration

#### Classes

| Class | Description |
|-------|-------------|
| [`Loader`](../docs/classes/phpDocumentor/Configuration/Loader.md) | Loads the template and user-defined configuration file from disk and creates a Configuration object from it.|
| [`Logging`](../docs/classes/phpDocumentor/Configuration/Logging.md) | Configuration definition for the logger.|
| [`Merger`](../docs/classes/phpDocumentor/Configuration/Merger.md) | Deep-merges any variable.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Configuration/ServiceProvider.md) | Provides a series of services in order to handle the configuration for phpDocumentor.|

### \phpDocumentor\Configuration\Merger\Annotation

#### Classes

| Class | Description |
|-------|-------------|
| [`Replace`](../docs/classes/phpDocumentor/Configuration/Merger/Annotation/Replace.md) | Declares that, when merging objects, the property with this annotation should be replaced and not merged with the<br />property of the same name in the secondary object.|

### \phpDocumentor\Console\Input

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgvInput`](../docs/classes/phpDocumentor/Console/Input/ArgvInput.md) | Argv input for the Console component of Symfony adapted to phpDocumentor.|

### \phpDocumentor\Console\Output

#### Classes

| Class | Description |
|-------|-------------|
| [`Output`](../docs/classes/phpDocumentor/Console/Output/Output.md) | A custom output class for our Console object that supports writing to the log.|

### \phpDocumentor\Descriptor

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgumentDescriptor`](../docs/classes/phpDocumentor/Descriptor/ArgumentDescriptor.md) | Descriptor representing a single Argument of a method or function.|
| [`ClassDescriptor`](../docs/classes/phpDocumentor/Descriptor/ClassDescriptor.md) | Descriptor representing a Class.|
| [`Collection`](../docs/classes/phpDocumentor/Descriptor/Collection.md) | Represents an easily accessible collection of elements.|
| [`ConstantDescriptor`](../docs/classes/phpDocumentor/Descriptor/ConstantDescriptor.md) | Descriptor representing a constant|
| [`DescriptorAbstract`](../docs/classes/phpDocumentor/Descriptor/DescriptorAbstract.md) | Base class for descriptors containing the most used options.|
| [`FileDescriptor`](../docs/classes/phpDocumentor/Descriptor/FileDescriptor.md) | Represents a file in the project.|
| [`FunctionDescriptor`](../docs/classes/phpDocumentor/Descriptor/FunctionDescriptor.md) | Descriptor representing a function.|
| [`InterfaceDescriptor`](../docs/classes/phpDocumentor/Descriptor/InterfaceDescriptor.md) | Descriptor representing an Interface.|
| [`MethodDescriptor`](../docs/classes/phpDocumentor/Descriptor/MethodDescriptor.md) | Descriptor representing a Method in a Class, Interface or Trait.|
| [`NamespaceDescriptor`](../docs/classes/phpDocumentor/Descriptor/NamespaceDescriptor.md) | Represents a namespace and its children for a project.|
| [`PackageDescriptor`](../docs/classes/phpDocumentor/Descriptor/PackageDescriptor.md) | Represents the package for a class, trait, interface or file.|
| [`ProjectAnalyzer`](../docs/classes/phpDocumentor/Descriptor/ProjectAnalyzer.md) | Analyzes a Project Descriptor and collects key information.|
| [`ProjectDescriptor`](../docs/classes/phpDocumentor/Descriptor/ProjectDescriptor.md) | Represents the entire project with its files, namespaces and indexes.|
| [`ProjectDescriptorBuilder`](../docs/classes/phpDocumentor/Descriptor/ProjectDescriptorBuilder.md) | Builds a Project Descriptor and underlying tree.|
| [`PropertyDescriptor`](../docs/classes/phpDocumentor/Descriptor/PropertyDescriptor.md) | Descriptor representing a property.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Descriptor/ServiceProvider.md) | This provider is responsible for registering the Descriptor component with the given Application.|
| [`TagDescriptor`](../docs/classes/phpDocumentor/Descriptor/TagDescriptor.md) | Base class for any tag descriptor and used when a tag has no specific descriptor.|
| [`TraitDescriptor`](../docs/classes/phpDocumentor/Descriptor/TraitDescriptor.md) | Descriptor representing a Trait.|

### \phpDocumentor\Descriptor\Builder

#### Classes

| Class | Description |
|-------|-------------|
| [`AssemblerAbstract`](../docs/classes/phpDocumentor/Descriptor/Builder/AssemblerAbstract.md) | Base class for all assemblers.|
| [`AssemblerFactory`](../docs/classes/phpDocumentor/Descriptor/Builder/AssemblerFactory.md) | Attempts to retrieve an Assembler for the provided criteria.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`AssemblerInterface`](../docs/classes/phpDocumentor/Descriptor/Builder/AssemblerInterface.md) | Interface for Assembler classes that transform data to specific Descriptor types.|

### \phpDocumentor\Descriptor\Builder\Reflector

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgumentAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/ArgumentAssembler.md) | Assembles an ArgumentDescriptor using an ArgumentReflector and ParamDescriptors.|
| [`AssemblerAbstract`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/AssemblerAbstract.md) | Base class for all assemblers.|
| [`ClassAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/ClassAssembler.md) | Assembles an ClassDescriptor using an ClassReflector.|
| [`ConstantAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/ConstantAssembler.md) | Assembles a ConstantDescriptor from a ConstantReflector.|
| [`FileAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/FileAssembler.md) | Assembles an FileDescriptor using an FileReflector and ParamDescriptors.|
| [`FunctionAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/FunctionAssembler.md) | Assembles a FunctionDescriptor from a FunctionReflector.|
| [`InterfaceAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/InterfaceAssembler.md) | Assembles an InterfaceDescriptor using an InterfaceReflector.|
| [`MethodAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/MethodAssembler.md) | Assembles a MethodDescriptor from a MethodReflector.|
| [`PropertyAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/PropertyAssembler.md) | Assembles a PropertyDescriptor from a PropertyReflector.|
| [`TraitAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/TraitAssembler.md) | Assembles an TraitDescriptor using an TraitReflector.|

### \phpDocumentor\Descriptor\Builder\Reflector\Tags

#### Classes

| Class | Description |
|-------|-------------|
| [`AuthorAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/AuthorAssembler.md) | Constructs a new descriptor from the Reflector for an `@author` tag.|
| [`DeprecatedAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/DeprecatedAssembler.md) | Constructs a new descriptor from the Reflector for an `@deprecated` tag.|
| [`ExampleAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/ExampleAssembler.md) | This class collects data from the example tag definition of the Reflection library, tries to find the correlating<br />example file on disk and creates a complete Descriptor from that.|
| [`GenericTagAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/GenericTagAssembler.md) | Base class for all assemblers.|
| [`LinkAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/LinkAssembler.md) | Constructs a new descriptor from the Reflector for an `@link` tag.|
| [`MethodAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/MethodAssembler.md) | Constructs a new descriptor from the Reflector for an `@method` tag.|
| [`ParamAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/ParamAssembler.md) | Constructs a new descriptor from the Reflector for an `@param` tag.|
| [`PropertyAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/PropertyAssembler.md) | Constructs a new descriptor from the Reflector for an `@property` tag.|
| [`ReturnAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/ReturnAssembler.md) | Constructs a new descriptor from the Reflector for an `@return` tag.|
| [`SeeAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/SeeAssembler.md) | Constructs a new Descriptor from a Reflector object for the `@see` tag.|
| [`SinceAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/SinceAssembler.md) | Constructs a new descriptor from the Reflector for an `@since` tag.|
| [`ThrowsAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/ThrowsAssembler.md) | Constructs a new descriptor from the Reflector for an `@throws` tag.|
| [`TypeCollectionAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/TypeCollectionAssembler.md) | Creates a Collection of type-related value objects for the given Type Collection from the Reflector.|
| [`UsesAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/UsesAssembler.md) | Base class for all assemblers.|
| [`VarAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/VarAssembler.md) | Constructs a new descriptor from the Reflector for an `@var` tag.|
| [`VersionAssembler`](../docs/classes/phpDocumentor/Descriptor/Builder/Reflector/Tags/VersionAssembler.md) | Constructs a new descriptor from the Reflector for an `@version` tag.|

### \phpDocumentor\Descriptor\Cache

#### Classes

| Class | Description |
|-------|-------------|
| [`ProjectDescriptorMapper`](../docs/classes/phpDocumentor/Descriptor/Cache/ProjectDescriptorMapper.md) | Maps a projectDescriptor to and from a cache instance.|

### \phpDocumentor\Descriptor\Example

#### Classes

| Class | Description |
|-------|-------------|
| [`Finder`](../docs/classes/phpDocumentor/Descriptor/Example/Finder.md) | Class used to find an example file&#039;s location based on a given ExampleDescriptor.|

### \phpDocumentor\Descriptor\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`MissingDependencyException`](../docs/classes/phpDocumentor/Descriptor/Exception/MissingDependencyException.md) | This exception is thrown when a required dependency is not included.|

### \phpDocumentor\Descriptor\Filter

#### Classes

| Class | Description |
|-------|-------------|
| [`ClassFactory`](../docs/classes/phpDocumentor/Descriptor/Filter/ClassFactory.md) | Retrieves a series of filters to manipulate a specific Descriptor with during building.|
| [`Filter`](../docs/classes/phpDocumentor/Descriptor/Filter/Filter.md) | Filter used to manipulate a descriptor after being build.|
| [`StripIgnore`](../docs/classes/phpDocumentor/Descriptor/Filter/StripIgnore.md) | Strips any Descriptor if the ignore tag is present with that element.|
| [`StripInternal`](../docs/classes/phpDocumentor/Descriptor/Filter/StripInternal.md) | Filters a Descriptor when the @internal inline tag, or normal tag, is used.|
| [`StripOnVisibility`](../docs/classes/phpDocumentor/Descriptor/Filter/StripOnVisibility.md) | Strips any Descriptor if their visibility is allowed according to the ProjectDescriptorBuilder.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`Filterable`](../docs/classes/phpDocumentor/Descriptor/Filter/Filterable.md) | Interface to determine which elements can be filtered and to provide a way to set errors on the descriptor.|

### \phpDocumentor\Descriptor\Interfaces

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ArgumentInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ArgumentInterface.md) | Describes the public interface for a descriptor of an Argument.|
| [`ChildInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ChildInterface.md) | Describes the public interface for any descriptor that is the child is another.|
| [`ClassInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ClassInterface.md) | Common interface representing the description of a class.|
| [`ConstantInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ConstantInterface.md) | Descriptor representing a constant on a class, trait, property or file.|
| [`ContainerInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ContainerInterface.md) | Interface representing the common interface for all elements that can contain sub-elements.|
| [`ElementInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ElementInterface.md) | Represents the public interface to which all descriptors should be held.|
| [`FileInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/FileInterface.md) | Describes the public interface for a description of a File.|
| [`FunctionInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/FunctionInterface.md) | Descriptor representing a global function in a file.|
| [`InterfaceInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/InterfaceInterface.md) | Represents the public interface for an interface descriptor.|
| [`MethodInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/MethodInterface.md) | Describes the public interface of the description for a method.|
| [`NamespaceInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/NamespaceInterface.md) | Describes the public interface for the description of a namespace.|
| [`PackageInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/PackageInterface.md) | Describes the public interface for a package descriptor.|
| [`ProjectInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/ProjectInterface.md) | Describes the public interface for the description of a project.|
| [`PropertyInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/PropertyInterface.md) | Descriptor representing a property on a class or trait.|
| [`TraitInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/TraitInterface.md) | Public interface definition for object representing traits.|
| [`TypeInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/TypeInterface.md) | |
| [`VisibilityInterface`](../docs/classes/phpDocumentor/Descriptor/Interfaces/VisibilityInterface.md) | |

### \phpDocumentor\Descriptor\ProjectDescriptor

#### Classes

| Class | Description |
|-------|-------------|
| [`Settings`](../docs/classes/phpDocumentor/Descriptor/ProjectDescriptor/Settings.md) | Contains the Settings for the current Project.|

### \phpDocumentor\Descriptor\Tag

#### Classes

| Class | Description |
|-------|-------------|
| [`AuthorDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/AuthorDescriptor.md) | Descriptor representing the author tag with a descriptor.|
| [`DeprecatedDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/DeprecatedDescriptor.md) | Descriptor representing the deprecated tag with a descriptor.|
| [`ExampleDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/ExampleDescriptor.md) | Descriptor representing the example tag with a descriptor.|
| [`LinkDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/LinkDescriptor.md) | Descriptor representing the link tag with a descriptor.|
| [`MethodDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/MethodDescriptor.md) | Base class for any tag descriptor and used when a tag has no specific descriptor.|
| [`ParamDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/ParamDescriptor.md) | Descriptor representing the param tag with a function or method.|
| [`PropertyDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/PropertyDescriptor.md) | Descriptor representing the property tag on a class or trait.|
| [`ReturnDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/ReturnDescriptor.md) | Descriptor representing the return tag on a function or method.|
| [`SeeDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/SeeDescriptor.md) | Base class for any tag descriptor and used when a tag has no specific descriptor.|
| [`SinceDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/SinceDescriptor.md) | Descriptor representing the since tag with another descriptor.|
| [`ThrowsDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/ThrowsDescriptor.md) | Descriptor representing the throws tag on a class or trait.|
| [`UsesDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/UsesDescriptor.md) | Descriptor representing the uses tag on any element.|
| [`VarDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/VarDescriptor.md) | Descriptor representing the var tag on a property.|
| [`VersionDescriptor`](../docs/classes/phpDocumentor/Descriptor/Tag/VersionDescriptor.md) | Descriptor representing the version tag on a class, interface, trait or file.|

### \phpDocumentor\Descriptor\Tag\BaseTypes

#### Classes

| Class | Description |
|-------|-------------|
| [`TypedAbstract`](../docs/classes/phpDocumentor/Descriptor/Tag/BaseTypes/TypedAbstract.md) | Base descriptor for tags that have a type associated with them.|
| [`TypedVariableAbstract`](../docs/classes/phpDocumentor/Descriptor/Tag/BaseTypes/TypedVariableAbstract.md) | Abstract class for Descriptors with a type and variable name.|

### \phpDocumentor\Descriptor\Type

#### Classes

| Class | Description |
|-------|-------------|
| [`BooleanDescriptor`](../docs/classes/phpDocumentor/Descriptor/Type/BooleanDescriptor.md) | A type representing a boolean.|
| [`CollectionDescriptor`](../docs/classes/phpDocumentor/Descriptor/Type/CollectionDescriptor.md) | Descriptor representing a collection or compound type of collection object.|
| [`FloatDescriptor`](../docs/classes/phpDocumentor/Descriptor/Type/FloatDescriptor.md) | |
| [`IntegerDescriptor`](../docs/classes/phpDocumentor/Descriptor/Type/IntegerDescriptor.md) | |
| [`StringDescriptor`](../docs/classes/phpDocumentor/Descriptor/Type/StringDescriptor.md) | |
| [`UnknownTypeDescriptor`](../docs/classes/phpDocumentor/Descriptor/Type/UnknownTypeDescriptor.md) | This class represents any Type that could not be identified.|

### \phpDocumentor\Descriptor\Validator

#### Classes

| Class | Description |
|-------|-------------|
| [`Error`](../docs/classes/phpDocumentor/Descriptor/Validator/Error.md) | Struct to record a validation error.|

### \phpDocumentor\Event

#### Classes

| Class | Description |
|-------|-------------|
| [`DebugEvent`](../docs/classes/phpDocumentor/Event/DebugEvent.md) | Event representing some debugging information for phpDocumentor.|
| [`Dispatcher`](../docs/classes/phpDocumentor/Event/Dispatcher.md) | Event Dispatching class.|
| [`EventAbstract`](../docs/classes/phpDocumentor/Event/EventAbstract.md) | Abstract class representing the base elements of a phpDocumentor event.|
| [`LogEvent`](../docs/classes/phpDocumentor/Event/LogEvent.md) | Logging event for phpDocumentor where information is output to the log or<br />stdout.|

### \phpDocumentor\Fileset

#### Classes

| Class | Description |
|-------|-------------|
| [`Collection`](../docs/classes/phpDocumentor/Fileset/Collection.md) | Files container handling directory scanning, project root detection and ignores.|
| [`CollectionTest`](../docs/classes/phpDocumentor/Fileset/CollectionTest.md) | Test case for Collection class.|
| [`File`](../docs/classes/phpDocumentor/Fileset/File.md) | |
| [`FileTest`](../docs/classes/phpDocumentor/Fileset/FileTest.md) | Test case for File class.|

### \phpDocumentor\Fileset\Collection

#### Classes

| Class | Description |
|-------|-------------|
| [`IgnorePatterns`](../docs/classes/phpDocumentor/Fileset/Collection/IgnorePatterns.md) | |
| [`IgnorePatternsTest`](../docs/classes/phpDocumentor/Fileset/Collection/IgnorePatternsTest.md) | Test case for IgnorePatterns class.|

### \phpDocumentor\GraphViz

#### Classes

| Class | Description |
|-------|-------------|
| [`Attribute`](../docs/classes/phpDocumentor/GraphViz/Attribute.md) | Class representing a single GraphViz attribute.|
| [`Edge`](../docs/classes/phpDocumentor/GraphViz/Edge.md) | Class representing an edge (arrow, line).|
| [`Exception`](../docs/classes/phpDocumentor/GraphViz/Exception.md) | Class representing an exception in this GraphViz component.|
| [`Graph`](../docs/classes/phpDocumentor/GraphViz/Graph.md) | Class representing a graph; this may be a main graph but also a subgraph.|
| [`GraphTest`](../docs/classes/phpDocumentor/GraphViz/GraphTest.md) | Generated by PHPUnit_SkeletonGenerator 1.2.0 on 2012-12-09 at 19:06:57.|
| [`Node`](../docs/classes/phpDocumentor/GraphViz/Node.md) | Class representing a node / element in a graph.|

### \phpDocumentor\GraphViz\Test

#### Classes

| Class | Description |
|-------|-------------|
| [`AttributeTest`](../docs/classes/phpDocumentor/GraphViz/Test/AttributeTest.md) | Test for the the class representing a GraphViz attribute.|
| [`EdgeTest`](../docs/classes/phpDocumentor/GraphViz/Test/EdgeTest.md) | Test for the the class representing a GraphViz edge (vertex).|
| [`NodeTest`](../docs/classes/phpDocumentor/GraphViz/Test/NodeTest.md) | Test for the the class representing a GraphViz node.|

### \phpDocumentor\Parser

#### Classes

| Class | Description |
|-------|-------------|
| [`Configuration`](../docs/classes/phpDocumentor/Parser/Configuration.md) | Configuration definition for the parser.|
| [`Exception`](../docs/classes/phpDocumentor/Parser/Exception.md) | Provides the basic exception for the parser package.|
| [`File`](../docs/classes/phpDocumentor/Parser/File.md) | Parses a single file into a FileDescriptor and adds it to the given ProjectBuilder.|
| [`Parser`](../docs/classes/phpDocumentor/Parser/Parser.md) | Class responsible for parsing the given file or files to the intermediate<br />structure file.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Parser/ServiceProvider.md) | This provider is responsible for registering the parser component with the given Application.|

### \phpDocumentor\Parser\Command\Project

#### Classes

| Class | Description |
|-------|-------------|
| [`ParseCommand`](../docs/classes/phpDocumentor/Parser/Command/Project/ParseCommand.md) | Parses the given source code and creates a structure file.|

### \phpDocumentor\Parser\Configuration

#### Classes

| Class | Description |
|-------|-------------|
| [`Files`](../docs/classes/phpDocumentor/Parser/Configuration/Files.md) | Represents the settings in the phpdoc.xml related to finding the files that are to be parsed.|

### \phpDocumentor\Parser\Event

#### Classes

| Class | Description |
|-------|-------------|
| [`PreFileEvent`](../docs/classes/phpDocumentor/Parser/Event/PreFileEvent.md) | Event thrown before the parsing of an individual file.|

### \phpDocumentor\Parser\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`FilesNotFoundException`](../docs/classes/phpDocumentor/Parser/Exception/FilesNotFoundException.md) | Exception that is thrown when the parser expects files but is unable to find them.|
| [`MissingDependencyException`](../docs/classes/phpDocumentor/Parser/Exception/MissingDependencyException.md) | This exception is thrown when a required dependency is not included.|

### \phpDocumentor\Parser\Util

#### Classes

| Class | Description |
|-------|-------------|
| [`ParserPopulator`](../docs/classes/phpDocumentor/Parser/Util/ParserPopulator.md) | |

### \phpDocumentor\Partials

#### Classes

| Class | Description |
|-------|-------------|
| [`Collection`](../docs/classes/phpDocumentor/Partials/Collection.md) | Represents an easily accessible collection of partials.|
| [`Partial`](../docs/classes/phpDocumentor/Partials/Partial.md) | |
| [`ServiceProvider`](../docs/classes/phpDocumentor/Partials/ServiceProvider.md) | This provider is responsible for registering the partials component with the given Application.|

### \phpDocumentor\Partials\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`MissingNameForPartialException`](../docs/classes/phpDocumentor/Partials/Exception/MissingNameForPartialException.md) | This exception is thrown when a required name is not set.|

### \phpDocumentor\Plugin

#### Classes

| Class | Description |
|-------|-------------|
| [`Parameter`](../docs/classes/phpDocumentor/Plugin/Parameter.md) | Model representing a plugin parameter|
| [`Plugin`](../docs/classes/phpDocumentor/Plugin/Plugin.md) | |
| [`ServiceProvider`](../docs/classes/phpDocumentor/Plugin/ServiceProvider.md) | |

### \phpDocumentor\Plugin\Core

#### Classes

| Class | Description |
|-------|-------------|
| [`Exception`](../docs/classes/phpDocumentor/Plugin/Core/Exception.md) | Exception object for the Core Plugin.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Plugin/Core/ServiceProvider.md) | Register all services and subservices necessary to get phpDocumentor up and running.|

### \phpDocumentor\Plugin\Core\Descriptor\Validator

#### Classes

| Class | Description |
|-------|-------------|
| [`ValidationValueObject`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/ValidationValueObject.md) | |
| [`ValidatorAbstract`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/ValidatorAbstract.md) | Base class for DocBlock Validations.|

### \phpDocumentor\Plugin\Core\Descriptor\Validator\Constraints\Classes

#### Classes

| Class | Description |
|-------|-------------|
| [`HasPackageWithSubpackage`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Classes/HasPackageWithSubpackage.md) | Validates whether a file, class, interface or trait always has a package if there is a subpackage present.|
| [`HasPackageWithSubpackageValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Classes/HasPackageWithSubpackageValidator.md) | Validates whether a file, class, interface or trait always has a package if there is a subpackage present.|
| [`HasSinglePackage`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Classes/HasSinglePackage.md) | Validates whether a file, class, interface or trait has not more than ! package tags.|
| [`HasSinglePackageValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Classes/HasSinglePackageValidator.md) | Validates whether a file, class, interface or trait has not more than 1 package tags.|
| [`HasSingleSubpackage`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Classes/HasSingleSubpackage.md) | Validates whether a file, class, interface or trait has not more than 1 subpackage tags.|
| [`HasSingleSubpackageValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Classes/HasSingleSubpackageValidator.md) | Validates whether a file, class, interface or trait has not more than 1 subpackage tags.|

### \phpDocumentor\Plugin\Core\Descriptor\Validator\Constraints\Functions

#### Classes

| Class | Description |
|-------|-------------|
| [`AreAllArgumentsValid`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/AreAllArgumentsValid.md) | Validates whether a function has a default return type in the docblock present.|
| [`AreAllArgumentsValidValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/AreAllArgumentsValidValidator.md) | Base class for constraint validators.|
| [`DoesArgumentNameMatchParam`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/DoesArgumentNameMatchParam.md) | Validates whether a function has a default return type in the docblock present.|
| [`DoesArgumentNameMatchParamValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/DoesArgumentNameMatchParamValidator.md) | Base class for constraint validators.|
| [`DoesArgumentTypehintMatchParam`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/DoesArgumentTypehintMatchParam.md) | Checks the typehint of the argument versus the @param tag.|
| [`DoesArgumentTypehintMatchParamValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/DoesArgumentTypehintMatchParamValidator.md) | Base class for constraint validators.|
| [`DoesParamsExists`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/DoesParamsExists.md) | Validates whether a function has a default return type in the docblock present.|
| [`DoesParamsExistsValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/DoesParamsExistsValidator.md) | Base class for constraint validators.|
| [`IsArgumentInDocBlock`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/IsArgumentInDocBlock.md) | Validates whether a function has a missing argument in the docblock.|
| [`IsArgumentInDocBlockValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/IsArgumentInDocBlockValidator.md) | Validates if a Method or Function&#039;s arguments all have an accompanying param tag in the DocBlock.|
| [`IsParamTypeNotAnIdeDefault`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/IsParamTypeNotAnIdeDefault.md) | Validates whether a function has a default param type in the docblock present.|
| [`IsParamTypeNotAnIdeDefaultValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/IsParamTypeNotAnIdeDefaultValidator.md) | Validates whether the type for a param tag with a Method or Function is not a known default.|
| [`IsReturnTypeNotAnIdeDefault`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/IsReturnTypeNotAnIdeDefault.md) | Validates whether a function has a default return type in the docblock present.|
| [`IsReturnTypeNotAnIdeDefaultValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Functions/IsReturnTypeNotAnIdeDefaultValidator.md) | Base class for constraint validators.|

### \phpDocumentor\Plugin\Core\Descriptor\Validator\Constraints\Property

#### Classes

| Class | Description |
|-------|-------------|
| [`HasSummary`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Property/HasSummary.md) | Detects whether a property has a summary, or an `@var` tag with a description.|
| [`HasSummaryValidator`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Constraints/Property/HasSummaryValidator.md) | Validates whether a property has a summary, or an `@var` tag with a description.|

### \phpDocumentor\Plugin\Core\Descriptor\Validator\Functions

#### Classes

| Class | Description |
|-------|-------------|
| [`AreAllArgumentsValid`](../docs/classes/phpDocumentor/Plugin/Core/Descriptor/Validator/Functions/AreAllArgumentsValid.md) | |

### \phpDocumentor\Plugin\Core\Transformer\Behaviour\Tag

#### Classes

| Class | Description |
|-------|-------------|
| [`AuthorTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/AuthorTag.md) | Behaviour that links to email addresses in the @author tag.|
| [`CoversTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/CoversTag.md) | Behaviour that adds support for the @covers tag|
| [`IgnoreTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/IgnoreTag.md) | Behaviour that adds support for @ignore tag.|
| [`InternalTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/InternalTag.md) | Behaviour that adds support for @internal inline tag.|
| [`LicenseTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/LicenseTag.md) | Behaviour that enables links to URLs in the @license tag.|
| [`MethodTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/MethodTag.md) | Behaviour that adds support for the @method tag|
| [`ParamTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/ParamTag.md) | Behaviour that adds support for the @param tags.|
| [`PropertyTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/PropertyTag.md) | Behaviour that adds support for the property tag|
| [`ReturnTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/ReturnTag.md) | Behaviour that adds support for the return tag|
| [`UsesTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/UsesTag.md) | Behaviour that adds support for the uses tag|
| [`VarTag`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Behaviour/Tag/VarTag.md) | Behaviour that adds support for the @method tag|

### \phpDocumentor\Plugin\Core\Transformer\Writer

#### Classes

| Class | Description |
|-------|-------------|
| [`Checkstyle`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Checkstyle.md) | Checkstyle transformation writer; generates checkstyle report|
| [`FileIo`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/FileIo.md) | Writer containing file system operations.|
| [`Pathfinder`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Pathfinder.md) | |
| [`Sourcecode`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Sourcecode.md) | Sourcecode transformation writer; generates syntax highlighted source files in a destination&#039;s subfolder.|
| [`Statistics`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Statistics.md) | Statistics transformation writer; generates statistic report as XML.|
| [`Xml`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml.md) | Converts the structural information of phpDocumentor into an XML file.|
| [`Xsl`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xsl.md) | XSL transformation writer; generates static HTML out of the structure and XSL templates.|

### \phpDocumentor\Plugin\Core\Transformer\Writer\Xml

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgumentConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/ArgumentConverter.md) | Converter used to create an XML Element representing a method or function argument.|
| [`ConstantConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/ConstantConverter.md) | Converter used to create an XML Element representing the constant and its DocBlock.|
| [`DocBlockConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/DocBlockConverter.md) | Converter used to create an XML Element representing a DocBlock and its tags.|
| [`InterfaceConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/InterfaceConverter.md) | Converter used to create an XML Element representing the interface and its Constants, Methods and DocBlock.|
| [`MethodConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/MethodConverter.md) | Converter used to create an XML Element representing the method, its arguments and its DocBlock.|
| [`PropertyConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/PropertyConverter.md) | Converter used to create an XML Element representing the property and its DocBlock.|
| [`TagConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/TagConverter.md) | Creates an XML Element &#039;tag&#039; and appends it to the provided parent element.|
| [`TraitConverter`](../docs/classes/phpDocumentor/Plugin/Core/Transformer/Writer/Xml/TraitConverter.md) | Converter used to create an XML Element representing the Trait and its Methods, Properties and DocBlock.|

### \phpDocumentor\Plugin\Core\Xslt

#### Classes

| Class | Description |
|-------|-------------|
| [`Extension`](../docs/classes/phpDocumentor/Plugin/Core/Xslt/Extension.md) | XSLT filters that can be used inside a template.|

### \phpDocumentor\Plugin\Graphs

#### Classes

| Class | Description |
|-------|-------------|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Plugin/Graphs/ServiceProvider.md) | |

### \phpDocumentor\Plugin\Graphs\Writer

#### Classes

| Class | Description |
|-------|-------------|
| [`Graph`](../docs/classes/phpDocumentor/Plugin/Graphs/Writer/Graph.md) | Writer responsible for generating various graphs.|

### \phpDocumentor\Plugin\LegacyNamespaceConverter

#### Classes

| Class | Description |
|-------|-------------|
| [`LegacyNamespaceFilter`](../docs/classes/phpDocumentor/Plugin/LegacyNamespaceConverter/LegacyNamespaceFilter.md) | Converts elements with underscores into a namespaced version.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Plugin/LegacyNamespaceConverter/ServiceProvider.md) | Converts all underscored class names into namespaces.|

### \phpDocumentor\Plugin\LegacyNamespaceConverter\Tests

#### Classes

| Class | Description |
|-------|-------------|
| [`LegacyNamespaceFilterTest`](../docs/classes/phpDocumentor/Plugin/LegacyNamespaceConverter/Tests/LegacyNamespaceFilterTest.md) | Tests the phpDocumentor\Plugin\LegacyNamespaceConverter\LegacyNamespaceFilter class.|

### \phpDocumentor\Plugin\Scrybe

#### Classes

| Class | Description |
|-------|-------------|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Plugin/Scrybe/ServiceProvider.md) | Creates and binds the components for the generation of manuals.|

### \phpDocumentor\Plugin\Scrybe\Command\Manual

#### Classes

| Class | Description |
|-------|-------------|
| [`BaseConvertCommand`](../docs/classes/phpDocumentor/Plugin/Scrybe/Command/Manual/BaseConvertCommand.md) | Abstract Command class containing the scaffolding for the subsequent converting commands.|
| [`ToHtmlCommand`](../docs/classes/phpDocumentor/Plugin/Scrybe/Command/Manual/ToHtmlCommand.md) | Command used to tell the application to convert from a format to HTML.|
| [`ToLatexCommand`](../docs/classes/phpDocumentor/Plugin/Scrybe/Command/Manual/ToLatexCommand.md) | Command used to tell the application to convert from a format to Latex.|
| [`ToPdfCommand`](../docs/classes/phpDocumentor/Plugin/Scrybe/Command/Manual/ToPdfCommand.md) | Command used to tell the application to convert from a format to PDF.|

### \phpDocumentor\Plugin\Scrybe\Converter

#### Classes

| Class | Description |
|-------|-------------|
| [`BaseConverter`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/BaseConverter.md) | |
| [`Factory`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Factory.md) | This factory attempts to create a converter given an input and output format and return that.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ConverterInterface`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/ConverterInterface.md) | This interface provides a basic contract between the Converters and all classes that want to use them.|
| [`ToHtmlInterface`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/ToHtmlInterface.md) | |
| [`ToLatexInterface`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/ToLatexInterface.md) | Interface that dictates the custom options that all converters that convert to Latex should have.|
| [`ToPdfInterface`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/ToPdfInterface.md) | Interface that dictates the custom options that all converters that convert to Latex should have.|

### \phpDocumentor\Plugin\Scrybe\Converter\Definition

#### Classes

| Class | Description |
|-------|-------------|
| [`Definition`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Definition/Definition.md) | Defines the basic properties for a single conversion process.|
| [`Factory`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Definition/Factory.md) | Factory class that is able to return a contract between an input and output format (Definition).|

### \phpDocumentor\Plugin\Scrybe\Converter\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`ConverterNotFoundException`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Exception/ConverterNotFoundException.md) | Exception indicating that a requested Converter could not be found.|

### \phpDocumentor\Plugin\Scrybe\Converter\Format

#### Classes

| Class | Description |
|-------|-------------|
| [`Collection`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Format/Collection.md) | A Collection containing all different text-bases file formats that are supported by Scrybe, their mmime-types and<br />available extensions.|
| [`Format`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Format/Format.md) | Defines a conversion format in Scrybe.|

### \phpDocumentor\Plugin\Scrybe\Converter\Format\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`FormatNotFoundException`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Format/Exception/FormatNotFoundException.md) | |

### \phpDocumentor\Plugin\Scrybe\Converter\Metadata

#### Classes

| Class | Description |
|-------|-------------|
| [`Assets`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/Assets.md) | This collection manages which assets were found during the discovery phase.|
| [`Glossary`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/Glossary.md) | The glossary is a collection containing a collection of terms and uses that were discovered during the discovery<br />phase.|
| [`TableOfContents`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/TableOfContents.md) | This collection manages which headings were discovered during the discovery phase and stores them as entries.|

### \phpDocumentor\Plugin\Scrybe\Converter\Metadata\TableOfContents

#### Classes

| Class | Description |
|-------|-------------|
| [`BaseEntry`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/TableOfContents/BaseEntry.md) | The Table of Contents entry provides essential information on the current entry, it&#039;s place in the structure and<br />where it points to.|
| [`File`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/TableOfContents/File.md) | The Table of Contents File describes a file and the headings it contains.|
| [`Heading`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/TableOfContents/Heading.md) | The Table of Contents File describes a headings and the Files and subentries it may contain.|
| [`Module`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/Metadata/TableOfContents/Module.md) | The Table of Contents module represents an independent section of the documentation.|

### \phpDocumentor\Plugin\Scrybe\Converter\RestructuredText

#### Classes

| Class | Description |
|-------|-------------|
| [`Document`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Document.md) | This is a customized RestructuredText document to register Scrybe-specific directives, roles and options.|
| [`ToHtml`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/ToHtml.md) | Class used to convert one or more RestructuredText documents to their HTML representation.|

### \phpDocumentor\Plugin\Scrybe\Converter\RestructuredText\Directives

#### Classes

| Class | Description |
|-------|-------------|
| [`CodeBlock`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Directives/CodeBlock.md) | Directive used to process `.. toctree::` and insert entries from the table of contents.|
| [`Figure`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Directives/Figure.md) | Directive used to process `.. figure::` and collect images as assets to be copied.|
| [`Image`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Directives/Image.md) | Directive used to process `.. image::` and collect images as assets to be copied.|
| [`Toctree`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Directives/Toctree.md) | Directive used to process `.. toctree::` and insert entries from the table of contents.|

### \phpDocumentor\Plugin\Scrybe\Converter\RestructuredText\Roles

#### Classes

| Class | Description |
|-------|-------------|
| [`Doc`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Roles/Doc.md) | The :doc: role creates a link to an external document.|

### \phpDocumentor\Plugin\Scrybe\Converter\RestructuredText\Visitors

#### Classes

| Class | Description |
|-------|-------------|
| [`Creator`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Visitors/Creator.md) | A specialized RestructuredText Parser/Visitor to provide assistance methods for the creation phase.|
| [`Discover`](../docs/classes/phpDocumentor/Plugin/Scrybe/Converter/RestructuredText/Visitors/Discover.md) | A specialized RestructuredText Parser/Visitor to aid in the discovery phase.|

### \phpDocumentor\Plugin\Scrybe\Template

#### Classes

| Class | Description |
|-------|-------------|
| [`Factory`](../docs/classes/phpDocumentor/Plugin/Scrybe/Template/Factory.md) | A factory used to retrieve a template engine given a simplified name.|
| [`Twig`](../docs/classes/phpDocumentor/Plugin/Scrybe/Template/Twig.md) | Template class to use Twig to generate templates.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`TemplateInterface`](../docs/classes/phpDocumentor/Plugin/Scrybe/Template/TemplateInterface.md) | |

### \phpDocumentor\Plugin\Twig

#### Classes

| Class | Description |
|-------|-------------|
| [`Extension`](../docs/classes/phpDocumentor/Plugin/Twig/Extension.md) | Basic extension adding phpDocumentor specific functionality for Twig<br />templates.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Plugin/Twig/ServiceProvider.md) | Provides a series of services that are necessary for Twig to work with phpDocumentor.|

#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ExtensionInterface`](../docs/classes/phpDocumentor/Plugin/Twig/ExtensionInterface.md) | An interface shared by all Twig interfaces intended for phpDocumentor.|

### \phpDocumentor\Plugin\Twig\Writer

#### Classes

| Class | Description |
|-------|-------------|
| [`Twig`](../docs/classes/phpDocumentor/Plugin/Twig/Writer/Twig.md) | A specialized writer which uses the Twig templating engine to convert<br />templates to HTML output.|

### \phpDocumentor\Reflection

#### Classes

| Class | Description |
|-------|-------------|
| [`BaseReflector`](../docs/classes/phpDocumentor/Reflection/BaseReflector.md) | Basic reflection providing support for events and basic properties as a<br />DocBlock and names.|
| [`BaseReflectorMock`](../docs/classes/phpDocumentor/Reflection/BaseReflectorMock.md) | Class for testing base reflector.|
| [`BaseReflectorTest`](../docs/classes/phpDocumentor/Reflection/BaseReflectorTest.md) | Class for testing base reflector.|
| [`ClassReflector`](../docs/classes/phpDocumentor/Reflection/ClassReflector.md) | Provides static reflection for a class.|
| [`ClassReflectorMock`](../docs/classes/phpDocumentor/Reflection/ClassReflectorMock.md) | Class for testing ClassReflector.|
| [`ClassReflectorTest`](../docs/classes/phpDocumentor/Reflection/ClassReflectorTest.md) | Class for testing ClassReflector.|
| [`ConstantReflector`](../docs/classes/phpDocumentor/Reflection/ConstantReflector.md) | Provides Static Reflection for file-level constants.|
| [`DocBlock`](../docs/classes/phpDocumentor/Reflection/DocBlock.md) | Parses the DocBlock for any structure.|
| [`DocBlockTest`](../docs/classes/phpDocumentor/Reflection/DocBlockTest.md) | Test class for phpDocumentor\Reflection\DocBlock|
| [`Exception`](../docs/classes/phpDocumentor/Reflection/Exception.md) | An exception specifically originating from the Reflection component.|
| [`FileReflector`](../docs/classes/phpDocumentor/Reflection/FileReflector.md) | Reflection class for a full file.|
| [`FunctionReflector`](../docs/classes/phpDocumentor/Reflection/FunctionReflector.md) | Provides Static Reflection for functions.|
| [`IncludeReflector`](../docs/classes/phpDocumentor/Reflection/IncludeReflector.md) | Basic reflection providing support for events and basic properties as a<br />DocBlock and names.|
| [`InterfaceReflector`](../docs/classes/phpDocumentor/Reflection/InterfaceReflector.md) | Basic reflection providing support for events and basic properties as a<br />DocBlock and names.|
| [`Lexer`](../docs/classes/phpDocumentor/Reflection/Lexer.md) | Custom lexer for phpDocumentor.|
| [`NodeExprMock`](../docs/classes/phpDocumentor/Reflection/NodeExprMock.md) | Class for testing PhpParser_Node_Expr.|
| [`NodeStmtMock`](../docs/classes/phpDocumentor/Reflection/NodeStmtMock.md) | Class for testing PhpParser_Node_Stmt.|
| [`NodeStmtMock2`](../docs/classes/phpDocumentor/Reflection/NodeStmtMock2.md) | Class for testing PhpParser_Node_Stmt.|
| [`PrettyPrinter`](../docs/classes/phpDocumentor/Reflection/PrettyPrinter.md) | Custom PrettyPrinter for phpDocumentor.|
| [`PrettyPrinterTest`](../docs/classes/phpDocumentor/Reflection/PrettyPrinterTest.md) | Class for testing the PrettyPrinter.|
| [`ReflectionAbstract`](../docs/classes/phpDocumentor/Reflection/ReflectionAbstract.md) | Provides basic event logging and dispatching for every reflection class.|
| [`TraitReflector`](../docs/classes/phpDocumentor/Reflection/TraitReflector.md) | Provides static reflection for a class.|
| [`Traverser`](../docs/classes/phpDocumentor/Reflection/Traverser.md) | The source code traverser that scans the given source code and transforms<br />it into tokens.|

### \phpDocumentor\Reflection\ClassReflector

#### Classes

| Class | Description |
|-------|-------------|
| [`ConstantReflector`](../docs/classes/phpDocumentor/Reflection/ClassReflector/ConstantReflector.md) | Provides Static Reflection for file-level constants.|
| [`MethodReflector`](../docs/classes/phpDocumentor/Reflection/ClassReflector/MethodReflector.md) | Provides Static Reflection for functions.|
| [`PropertyReflector`](../docs/classes/phpDocumentor/Reflection/ClassReflector/PropertyReflector.md) | Basic reflection providing support for events and basic properties as a<br />DocBlock and names.|

### \phpDocumentor\Reflection\DocBlock

#### Classes

| Class | Description |
|-------|-------------|
| [`Context`](../docs/classes/phpDocumentor/Reflection/DocBlock/Context.md) | The context in which a DocBlock occurs.|
| [`Description`](../docs/classes/phpDocumentor/Reflection/DocBlock/Description.md) | Parses a Description of a DocBlock or tag.|
| [`DescriptionTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/DescriptionTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Description|
| [`Location`](../docs/classes/phpDocumentor/Reflection/DocBlock/Location.md) | The location a DocBlock occurs within a file.|
| [`Serializer`](../docs/classes/phpDocumentor/Reflection/DocBlock/Serializer.md) | Serializes a DocBlock instance.|
| [`Tag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag.md) | Parses a tag definition for a DocBlock.|
| [`TagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/TagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\VarTag|

### \phpDocumentor\Reflection\DocBlock\Tag

#### Classes

| Class | Description |
|-------|-------------|
| [`AuthorTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/AuthorTag.md) | Reflection class for an @author tag in a Docblock.|
| [`CoversTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/CoversTag.md) | Reflection class for a @covers tag in a Docblock.|
| [`CoversTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/CoversTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\CoversTag|
| [`DeprecatedTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/DeprecatedTag.md) | Reflection class for a @deprecated tag in a Docblock.|
| [`DeprecatedTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/DeprecatedTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\DeprecatedTag|
| [`ExampleTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ExampleTag.md) | Reflection class for a @example tag in a Docblock.|
| [`ExampleTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ExampleTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\ExampleTag|
| [`LinkTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/LinkTag.md) | Reflection class for a @link tag in a Docblock.|
| [`LinkTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/LinkTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\LinkTag|
| [`MethodTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/MethodTag.md) | Reflection class for a @method in a Docblock.|
| [`MethodTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/MethodTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\MethodTag|
| [`ParamTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ParamTag.md) | Reflection class for a @param tag in a Docblock.|
| [`ParamTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ParamTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\ParamTag|
| [`PropertyReadTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/PropertyReadTag.md) | Reflection class for a @property-read tag in a Docblock.|
| [`PropertyTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/PropertyTag.md) | Reflection class for a @property tag in a Docblock.|
| [`PropertyWriteTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/PropertyWriteTag.md) | Reflection class for a @property-write tag in a Docblock.|
| [`ReturnTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ReturnTag.md) | Reflection class for a @return tag in a Docblock.|
| [`ReturnTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ReturnTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\ReturnTag|
| [`SeeTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/SeeTag.md) | Reflection class for a @see tag in a Docblock.|
| [`SeeTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/SeeTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\SeeTag|
| [`SinceTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/SinceTag.md) | Reflection class for a @since tag in a Docblock.|
| [`SinceTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/SinceTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\SinceTag|
| [`SourceTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/SourceTag.md) | Reflection class for a @source tag in a Docblock.|
| [`SourceTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/SourceTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\SourceTag|
| [`ThrowsTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ThrowsTag.md) | Reflection class for a @throws tag in a Docblock.|
| [`ThrowsTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/ThrowsTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\ThrowsTag|
| [`UsesTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/UsesTag.md) | Reflection class for a @uses tag in a Docblock.|
| [`UsesTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/UsesTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\UsesTag|
| [`VarTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/VarTag.md) | Reflection class for a @var tag in a Docblock.|
| [`VarTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/VarTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\VarTag|
| [`VersionTag`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/VersionTag.md) | Reflection class for a @version tag in a Docblock.|
| [`VersionTagTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Tag/VersionTagTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Tag\VersionTag|

### \phpDocumentor\Reflection\DocBlock\Type

#### Classes

| Class | Description |
|-------|-------------|
| [`Collection`](../docs/classes/phpDocumentor/Reflection/DocBlock/Type/Collection.md) | Collection|
| [`CollectionTest`](../docs/classes/phpDocumentor/Reflection/DocBlock/Type/CollectionTest.md) | Test class for \phpDocumentor\Reflection\DocBlock\Type\Collection|

### \phpDocumentor\Reflection\Event

#### Classes

| Class | Description |
|-------|-------------|
| [`ExportDocBlockTagEvent`](../docs/classes/phpDocumentor/Reflection/Event/ExportDocBlockTagEvent.md) | Abstract class representing the base elements of a phpDocumentor event.|
| [`PostDocBlockExtractionEvent`](../docs/classes/phpDocumentor/Reflection/Event/PostDocBlockExtractionEvent.md) | Abstract class representing the base elements of a phpDocumentor event.|

### \phpDocumentor\Reflection\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`UnparsableFile`](../docs/classes/phpDocumentor/Reflection/Exception/UnparsableFile.md) | Exception representing any situation where the file is not parsable.|
| [`UnreadableFile`](../docs/classes/phpDocumentor/Reflection/Exception/UnreadableFile.md) | Exception representing any error in the Reflection library due to a file not<br />being readable or accessible.|

### \phpDocumentor\Reflection\FunctionReflector

#### Classes

| Class | Description |
|-------|-------------|
| [`ArgumentReflector`](../docs/classes/phpDocumentor/Reflection/FunctionReflector/ArgumentReflector.md) | Basic reflection providing support for events and basic properties as a<br />DocBlock and names.|

### \phpDocumentor\Transformer

#### Classes

| Class | Description |
|-------|-------------|
| [`Configuration`](../docs/classes/phpDocumentor/Transformer/Configuration.md) | Configuration definition for the transformer.|
| [`Exception`](../docs/classes/phpDocumentor/Transformer/Exception.md) | Provides the basic exception for the parser package.|
| [`ServiceProvider`](../docs/classes/phpDocumentor/Transformer/ServiceProvider.md) | This provider is responsible for registering the transformer component with the given Application.|
| [`Template`](../docs/classes/phpDocumentor/Transformer/Template.md) | Model representing a template.|
| [`Transformation`](../docs/classes/phpDocumentor/Transformer/Transformation.md) | Class representing a single Tra