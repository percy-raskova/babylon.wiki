# Test-Driven Development Playbook for Devin

## Table of Contents

1. [[Introduction](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#introduction)](#introduction)
2. [[TDD Philosophy and Principles](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#tdd-philosophy-and-principles)](#tdd-philosophy-and-principles)
3. [[TDD Workflow for Devin](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#tdd-workflow-for-devin)](#tdd-workflow-for-devin)
4. [[Test Patterns](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#test-patterns)](#test-patterns)
5. [[Implementation Patterns](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#implementation-patterns)](#implementation-patterns)
6. [[Refactoring Guidelines](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#refactoring-guidelines)](#refactoring-guidelines)
7. [[Project-Specific TDD Patterns](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#project-specific-tdd-patterns)](#project-specific-tdd-patterns)
8. [[Integration with Project Architecture](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#integration-with-project-architecture)](#integration-with-project-architecture)
9. [[Common Pitfalls and Solutions](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#common-pitfalls-and-solutions)](#common-pitfalls-and-solutions)
10. [[Quality Metrics and Validation](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#quality-metrics-and-validation)](#quality-metrics-and-validation)
11. [[Appendix: Code Examples](https://claude.ai/chat/d2ff6dea-dcc3-4516-beb4-bceef3a66599#appendix-code-examples)](#appendix-code-examples)

## Introduction

This playbook provides comprehensive guidance for implementing Test-Driven Development (TDD) in "The Fall of Babylon" project. It is specifically tailored for Devin AI to align with our development philosophy and ensure consistent, high-quality code implementation.

TDD is not just a testing methodology but a design approach that leads to cleaner code, better architecture, and higher confidence in system behavior. As Kent Beck states, "Clean code that works is the goal of Test-Driven Development." This playbook translates that philosophy into practical guidelines for Devin's implementation process.

### Purpose

- Establish a consistent TDD workflow for all project components
- Provide detailed guidance on test creation, implementation, and refactoring
- Ensure alignment with the project's architectural patterns
- Maximize code quality and maintainability

### Using This Playbook

Devin should reference this playbook when:
- Implementing new features or components
- Fixing bugs in existing code
- Refactoring code for improved performance or design
- Integrating components across system boundaries

## TDD Philosophy and Principles

### Core TDD Cycle

1. **Red**: Write a failing test for the functionality you want to implement
2. **Green**: Implement the simplest solution that makes the test pass
3. **Refactor**: Improve the implementation without changing its behavior

### Guiding Principles

1. **Tests First**: Never write production code without a failing test
2. **Minimalism**: Write the simplest test that could possibly fail
3. **Incremental Progress**: Take small steps; maintain working code at all times
4. **Clean Design**: Use tests to drive good design decisions
5. **Feedback Loop**: Maintain a rapid feedback cycle (test → code → refactor)

### TDD Benefits for "The Fall of Babylon"

1. **Design Evolution**: TDD supports the emergent design necessary for complex systems like our RAG implementation and social/political modeling
2. **Confidence in Refactoring**: Critical for implementing features like context window management and pre-embeddings
3. **Living Documentation**: Tests document the expected behavior of the contradiction analysis system and economic models
4. **Regression Prevention**: Vital for ensuring stability as we integrate vector databases and metrics collection

## TDD Workflow for Devin

### 1. Understanding the Feature

Before writing any test, Devin should:

1. **Analyze Requirements**: Thoroughly understand what the feature should accomplish
2. **Identify Boundaries**: Determine the scope and interfaces of the component
3. **Consider Edge Cases**: Identify potential error conditions and boundary cases
4. **Review Existing Tests**: Understand how similar features are tested

### 2. Test Creation

For each feature, Devin should follow this testing sequence:

1. **Write Starter Test**: Begin with the simplest possible test case
   ```python
   def test_empty_context_window_has_zero_tokens():
       context_window = ContextWindow()
       self.assertEqual(0, context_window.total_tokens)
   ```

2. **Implement Child Tests**: Expand to cover more specific behaviors
   ```python
   def test_context_window_tracks_token_count_when_adding_content():
       context_window = ContextWindow()
       context_window.add_content("Hello world", tokens=2)
       self.assertEqual(2, context_window.total_tokens)
   ```

3. **Test Edge Cases**: Include tests for boundary conditions
   ```python
   def test_context_window_raises_exception_when_exceeding_token_limit():
       context_window = ContextWindow(max_tokens=10)
       with self.assertRaises(TokenLimitExceededError):
           context_window.add_content("Content that exceeds limit", tokens=15)
   ```

### 3. Implementation Process

For each test, Devin should:

1. **Fake Implementation**: Start with the simplest implementation that passes the test
   ```python
   class ContextWindow:
       def __init__(self):
           self.total_tokens = 0
   ```

2. **Obvious Implementation**: When the solution is clear, implement it directly
   ```python
   class ContextWindow:
       def __init__(self, max_tokens=None):
           self.total_tokens = 0
           self.max_tokens = max_tokens
           self.contents = []
           
       def add_content(self, content, tokens):
           if self.max_tokens and self.total_tokens + tokens > self.max_tokens:
               raise TokenLimitExceededError("Token limit exceeded")
           self.total_tokens += tokens
           self.contents.append((content, tokens))
   ```

3. **Triangulation**: When uncertain about the implementation, use multiple tests to guide the solution
   ```python
   # Test 1
   def test_context_window_removes_least_relevant_when_prioritizing():
       context_window = ContextWindow(max_tokens=10)
       context_window.add_content("Important", tokens=5, relevance=0.9)
       context_window.add_content("Less important", tokens=5, relevance=0.2)
       context_window.add_content("Very important", tokens=5, relevance=1.0)
       
       # This should remove "Less important" to make room
       context_window.prioritize()
       
       self.assertEqual(10, context_window.total_tokens)
       self.assertEqual(2, len(context_window.contents))
   ```

### 4. Refactoring

After achieving passing tests, Devin should:

1. **Identify Duplication**: Look for repeated patterns in code
2. **Extract Methods**: Move duplicated or complex logic into separate methods
3. **Improve Naming**: Ensure classes, methods, and variables have clear, descriptive names
4. **Simplify Logic**: Eliminate unnecessary complexity
5. **Apply Design Patterns**: Introduce appropriate patterns when needed

### 5. Documentation

For each component, Devin should:

1. **Document Public API**: Provide clear documentation for public methods
2. **Explain Design Decisions**: Document why specific approaches were chosen
3. **Include Usage Examples**: Demonstrate how to use the component

## Test Patterns

### Isolated Test

Each test should run independently, without relying on state from other tests.

```python
# Good: Each test sets up its own state
def test_embedding_manager_caches_results():
    embedding_manager = EmbeddingManager()
    embedding_manager.get_embedding("test content")
    self.assertTrue(embedding_manager.is_cached("test content"))
```

### Assert First

Write the assertion before implementing the test body.

```python
def test_contradiction_analyzer_identifies_primary_contradiction():
    # First write the assertion
    self.assertEqual("class_conflict", analyzer.primary_contradiction.name)
    
    # Then implement the test setup
    analyzer = ContradictionAnalyzer()
    analyzer.add_contradiction("class_conflict", intensity=0.9)
    analyzer.add_contradiction("resource_depletion", intensity=0.5)
```

### Test Data

Use meaningful, minimal test data that clearly communicates intent.

```python
# Good: Clear, minimal test data
def test_economic_model_calculates_profit_rate():
    model = EconomicModel(
        constant_capital=1000,  # Machinery, raw materials
        variable_capital=500,   # Labor costs
        surplus_value=300       # Profit
    )
    self.assertEqual(0.2, model.calculate_profit_rate())
```

### Test List

Before implementing a feature, create a list of test cases to cover.

Example test list for Context Window Management:
- Test empty context window initialization
- Test adding content to context window
- Test removing content from context window
- Test context window respects token limits
- Test prioritization of content based on relevance
- Test context window serialization and deserialization
- Test error handling for invalid inputs

### Self Shunt

Use the test case itself as a collaborator to verify interactions.

```python
def test_metrics_collector_notifies_listeners():
    # Self-shunt pattern
    class TestListener:
        def __init__(self):
            self.notified = False
            
        def on_metric_collected(self, metric_name, value):
            self.notified = True
    
    listener = TestListener()
    collector = MetricsCollector()
    collector.add_listener(listener)
    collector.record_metric("test_metric", 42)
    
    self.assertTrue(listener.notified)
```

## Implementation Patterns

### Fake It ('Til You Make It)

Start with the simplest implementation that passes the test, then gradually refine it.

```python
# Step 1: Fake implementation
def calculate_profit_rate(self):
    return 0.2  # Just enough to pass the first test

# Step 2: Slightly more realistic
def calculate_profit_rate(self):
    return self.surplus_value / (self.constant_capital + self.variable_capital)
```

### Triangulation

Use multiple test cases to drive toward a more general implementation.

```python
# Test 1: Simple case
def test_simple_embedding():
    manager = EmbeddingManager()
    embedding = manager.get_embedding("test")
    self.assertEqual(768, len(embedding))

# Test 2: Forcing a more general solution
def test_different_embedding_dimensions():
    manager = EmbeddingManager(dimension=1024)
    embedding = manager.get_embedding("test")
    self.assertEqual(1024, len(embedding))
```

### Obvious Implementation

When the solution is clear, implement it directly without faking.

```python
def calculate_distance(self, embedding1, embedding2):
    return np.linalg.norm(np.array(embedding1) - np.array(embedding2))
```

### One to Many

Implement operations for a single item before generalizing to collections.

```python
# First implement for single item
def test_process_single_entity():
    processor = EntityProcessor()
    result = processor.process(Entity("test"))
    self.assertEqual("PROCESSED_test", result.name)
    
# Then extend to collections
def test_process_multiple_entities():
    processor = EntityProcessor()
    entities = [Entity("test1"), Entity("test2")]
    results = processor.process_many(entities)
    self.assertEqual(2, len(results))
    self.assertEqual("PROCESSED_test1", results[0].name)
```

## Refactoring Guidelines

### When to Refactor

Devin should refactor after each successful test implementation, specifically looking for:

1. **Duplication**: Repeated code or patterns
2. **Complex Methods**: Methods exceeding 15-20 lines
3. **Unclear Intent**: Code that requires comments to understand
4. **Feature Envy**: Methods that use features of other classes more than their own
5. **Long Parameter Lists**: Methods with more than 3-4 parameters

### Refactoring Techniques

#### Extract Method

Move a code fragment to a separate method with a descriptive name.

```python
# Before
def analyze_contradictions(self):
    primary = None
    max_intensity = 0
    for contradiction in self.contradictions:
        if contradiction.intensity > max_intensity:
            max_intensity = contradiction.intensity
            primary = contradiction
    return primary

# After
def analyze_contradictions(self):
    return self._find_primary_contradiction()
    
def _find_primary_contradiction(self):
    primary = None
    max_intensity = 0
    for contradiction in self.contradictions:
        if contradiction.intensity > max_intensity:
            max_intensity = contradiction.intensity
            primary = contradiction
    return primary
```

#### Move Method

Move a method to another class where it belongs more naturally.

```python
# Before: Method in wrong class
class EmbeddingManager:
    def calculate_similarity(self, embedding1, embedding2):
        # Similarity calculation logic
        
# After: Method moved to appropriate class
class EmbeddingUtils:
    def calculate_similarity(self, embedding1, embedding2):
        # Similarity calculation logic
```

#### Extract Interface

Create an interface to represent a common contract.

```python
from abc import ABC, abstractmethod

class MetricsProvider(ABC):
    @abstractmethod
    def collect_metrics(self):
        pass
        
    @abstractmethod
    def get_metric(self, name):
        pass
```

#### Replace Conditional with Polymorphism

Replace conditional logic with polymorphic method calls.

```python
# Before
def create_embedding(self, text, model_type):
    if model_type == "openai":
        # OpenAI embedding logic
    elif model_type == "sentence-transformer":
        # Sentence-transformer logic
    else:
        raise ValueError(f"Unknown model type: {model_type}")
        
# After
class OpenAIEmbedder(Embedder):
    def create_embedding(self, text):
        # OpenAI embedding logic
        
class SentenceTransformerEmbedder(Embedder):
    def create_embedding(self, text):
        # Sentence-transformer logic
```

## Project-Specific TDD Patterns

### RAG System Testing

For testing Retrieval Augmented Generation components:

1. **Mock External Services**: Use mocks for OpenAI API and other external services
   ```python
   def test_embedding_manager_with_mock_api():
       mock_api = MockOpenAIAPI()
       mock_api.add_response("test content", [0.1, 0.2, 0.3])
       
       manager = EmbeddingManager(api=mock_api)
       embedding = manager.get_embedding("test content")
       
       self.assertEqual([0.1, 0.2, 0.3], embedding)
   ```

2. **Test Caching Behavior**: Verify that embeddings are properly cached
   ```python
   def test_embedding_caching():
       mock_api = MockOpenAIAPI()
       manager = EmbeddingManager(api=mock_api)
       
       # First call should use the API
       manager.get_embedding("test content")
       self.assertEqual(1, mock_api.call_count)
       
       # Second call should use the cache
       manager.get_embedding("test content")
       self.assertEqual(1, mock_api.call_count)  # Count shouldn't increase
   ```

3. **Test Object Lifecycle**: Verify that objects move through expected states
   ```python
   def test_object_lifecycle():
       lifecycle = ObjectLifecycle()
       obj = TestObject("test")
       
       lifecycle.register(obj)
       self.assertEqual("REGISTERED", obj.state)
       
       lifecycle.activate(obj)
       self.assertEqual("ACTIVE", obj.state)
       
       lifecycle.deactivate(obj)
       self.assertEqual("INACTIVE", obj.state)
   ```

### Vector Database Testing

For testing ChromaDB integration:

1. **Use In-Memory Database**: Test with in-memory ChromaDB for speed and isolation
   ```python
   def test_chroma_manager():
       manager = ChromaManager(persist_directory=None)  # In-memory mode
       manager.create_collection("test")
       self.assertTrue(manager.collection_exists("test"))
   ```

2. **Test Collection Operations**: Verify collection management functionality
   ```python
   def test_collection_operations():
       manager = ChromaManager(persist_directory=None)
       manager.create_collection("test")
       
       # Add document
       manager.add_document("test", "doc1", "This is a test document", {"source": "test"})
       
       # Query
       results = manager.query("test", "document", n_results=1)
       self.assertEqual(1, len(results))
       self.assertEqual("doc1", results[0]["id"])
   ```

### Metrics Collection Testing

For testing metrics collection system:

1. **Test Metric Recording**: Verify metrics are properly recorded
   ```python
   def test_metric_recording():
       collector = MetricsCollector()
       collector.record_metric("test_metric", 42)
       
       metrics = collector.get_metrics()
       self.assertEqual(1, len(metrics))
       self.assertEqual(42, metrics[0]["value"])
   ```

2. **Test Threshold Monitoring**: Verify threshold violations are detected
   ```python
   def test_threshold_violation():
       collector = MetricsCollector()
       collector.set_threshold("cpu_usage", 90)
       
       collector.record_metric("cpu_usage", 95)
       
       violations = collector.get_threshold_violations()
       self.assertEqual(1, len(violations))
       self.assertEqual("cpu_usage", violations[0]["metric"])
   ```

## Integration with Project Architecture

### Testing XML Data Structures

For testing XML-based data models:

1. **Test XML Parsing**: Verify that XML data is correctly parsed
   ```python
   def test_contradiction_xml_parsing():
       xml_data = """
       <contradiction>
           <name>class_conflict</name>
           <intensity>0.9</intensity>
           <description>Conflict between social classes</description>
       </contradiction>
       """
       
       parser = ContradictionParser()
       contradiction = parser.parse(xml_data)
       
       self.assertEqual("class_conflict", contradiction.name)
       self.assertEqual(0.9, contradiction.intensity)
   ```

2. **Test XML Generation**: Verify that model objects can be serialized to XML
   ```python
   def test_contradiction_xml_generation():
       contradiction = Contradiction("class_conflict", 0.9, "Conflict between social classes")
       parser = ContradictionParser()
       
       xml_data = parser.to_xml(contradiction)
       
       self.assertIn("<name>class_conflict</name>", xml_data)
       self.assertIn("<intensity>0.9</intensity>", xml_data)
   ```

### Testing Economic Models

For testing Marxist economic models:

1. **Test Rate of Profit Calculation**: Verify economic calculations
   ```python
   def test_rate_of_profit():
       model = EconomicModel()
       model.set_constant_capital(1000)  # Machinery, raw materials
       model.set_variable_capital(500)   # Labor costs
       model.set_surplus_value(300)      # Profit
       
       self.assertEqual(0.2, model.calculate_rate_of_profit())
   ```

2. **Test Crisis Detection**: Verify crisis detection logic
   ```python
   def test_crisis_detection():
       model = EconomicModel()
       model.set_organic_composition(4.0)  # Ratio of constant to variable capital
       model.set_profit_rate(0.05)        # Very low profit rate
       
       self.assertTrue(model.is_in_crisis())
   ```

## Common Pitfalls and Solutions

### Brittle Tests

**Problem**: Tests that fail when implementation details change, even though behavior remains correct.

**Solution**: Test behavior, not implementation.

```python
# Brittle test - coupled to implementation
def test_brittle():
    manager = EmbeddingManager()
    manager.get_embedding("test")
    self.assertEqual(1, len(manager._cache))  # Relying on internal _cache

# Better test - focuses on behavior
def test_better():
    manager = EmbeddingManager()
    manager.get_embedding("test")
    self.assertTrue(manager.is_cached("test"))  # Using public API
```

### Test Interdependence

**Problem**: Tests that depend on state from previous tests.

**Solution**: Ensure each test sets up its own complete environment.

```python
def setUp(self):
    # Reset shared state before each test
    self.manager = EmbeddingManager()
    self.test_data = "test content"
```

### Over-Specified Tests

**Problem**: Tests that specify too many details, making refactoring difficult.

**Solution**: Focus on essential outcomes, not implementation details.

```python
# Over-specified
def test_over_specified():
    analyzer = ContradictionAnalyzer()
    analyzer.add_contradiction("class_conflict", 0.9)
    analyzer.add_contradiction("resource_depletion", 0.5)
    
    # Specifies exact algorithm details
    self.assertEqual(2, len(analyzer._contradictions))
    self.assertEqual("class_conflict", analyzer._contradictions[0].name)
    
# Better - focuses on essential outcome
def test_better_specified():
    analyzer = ContradictionAnalyzer()
    analyzer.add_contradiction("class_conflict", 0.9)
    analyzer.add_contradiction("resource_depletion", 0.5)
    
    # Tests only the required behavior
    primary = analyzer.get_primary_contradiction()
    self.assertEqual("class_conflict", primary.name)
```

### Slow Tests

**Problem**: Tests that take too long to run, discouraging frequent execution.

**Solution**: 
- Use in-memory databases instead of disk-based ones
- Mock external services
- Split tests into fast and slow suites

```python
# Fast test using mocks
def test_fast_embedding():
    mock_api = MockOpenAIAPI()
    manager = EmbeddingManager(api=mock_api)
    embedding = manager.get_embedding("test")
    self.assertIsNotNone(embedding)
```

## Quality Metrics and Validation

### Code Coverage

Aim for at least 80% test coverage for all components, with 100% coverage for critical systems like:
- RAG system components
- Economic model calculations
- ChromaDB integration

```python
# Example for running coverage
# pytest --cov=babylon --cov-report=xml --cov-report=term
```

### Test Performance

- Unit tests should complete in under 1 second
- Integration tests should complete in under 10 seconds
- The full test suite should run in under 10 minutes

### Test Quality Checklist

For each component, tests should cover:

1. **Normal Operation**: Expected behavior with valid inputs
2. **Edge Cases**: Behavior at boundary conditions
3. **Error Conditions**: Proper error handling for invalid inputs
4. **Resource Management**: Proper allocation and cleanup of resources
5. **Concurrency**: Thread-safety if applicable

## Appendix: Code Examples

### Complete TDD Example for Context Window Management

This example demonstrates the TDD process for implementing a Context Window component for the RAG system.

#### Step 1: Write First Test

```python
def test_empty_context_window_has_zero_tokens():
    context_window = ContextWindow()
    self.assertEqual(0, context_window.total_tokens)
```

#### Step 2: Minimal Implementation

```python
class ContextWindow:
    def __init__(self):
        self.total_tokens = 0
```

#### Step 3: Add Test for Adding Content

```python
def test_add_content_increases_token_count():
    context_window = ContextWindow()
    context_window.add_content("Test content", tokens=5)
    self.assertEqual(5, context_window.total_tokens)
```

#### Step 4: Implement Add Content

```python
class ContextWindow:
    def __init__(self):
        self.total_tokens = 0
        self.contents = []
        
    def add_content(self, content, tokens):
        self.total_tokens += tokens
        self.contents.append((content, tokens))
```

#### Step 5: Test Token Limit

```python
def test_respects_token_limit():
    context_window = ContextWindow(max_tokens=10)
    context_window.add_content("Content 1", tokens=6)
    context_window.add_content("Content 2", tokens=6)
    
    # Should enforce the limit
    self.assertEqual(10, context_window.total_tokens)
    self.assertEqual(1, len(context_window.contents))
```

#### Step 6: Implement Token Limit

```python
class ContextWindow:
    def __init__(self, max_tokens=None):
        self.total_tokens = 0
        self.contents = []
        self.max_tokens = max_tokens
        
    def add_content(self, content, tokens):
        if self.max_tokens and tokens > self.max_tokens:
            raise ValueError(f"Content exceeds maximum token limit of {self.max_tokens}")
            
        if self.max_tokens and self.total_tokens + tokens > self.max_tokens:
            # Remove content until we have space
            while self.total_tokens + tokens > self.max_tokens and self.contents:
                removed_content, removed_tokens = self.contents.pop(0)
                self.total_tokens -= removed_tokens
                
        self.total_tokens += tokens
        self.contents.append((content, tokens))
```

#### Step 7: Test Relevance-Based Prioritization

```python
def test_prioritize_by_relevance():
    context_window = ContextWindow(max_tokens=10)
    context_window.add_content("Low relevance", tokens=5, relevance=0.2)
    context_window.add_content("High relevance", tokens=5, relevance=0.9)
    
    # Try to add content that would exceed the limit
    context_window.add_content("Medium relevance", tokens=5, relevance=0.5)
    
    # Should keep high and medium relevance, remove low
    contents = [c[0] for c in context_window.contents]
    self.assertEqual(2, len(contents))
    self.assertIn("High relevance", contents)
    self.assertIn("Medium relevance", contents)
    self.assertNotIn("Low relevance", contents)
```

#### Step 8: Implement Prioritization

```python
class ContextWindow:
    def __init__(self, max_tokens=None):
        self.total_tokens = 0
        self.contents = []
        self.max_tokens = max_tokens
        
    def add_content(self, content, tokens, relevance=0.0):
        if self.max_tokens and tokens > self.max_tokens:
            raise ValueError(f"Content exceeds maximum token limit of {self.max_tokens}")
            
        if self.max_tokens and self.total_tokens + tokens > self.max_tokens:
            self._make_space_for_content(tokens, relevance)
                
        self.total_tokens += tokens
        self.contents.append((content, tokens, relevance))
        
    def _make_space_for_content(self, tokens_needed, min_relevance=0.0):
        # Sort by relevance (ascending)
        self.contents.sort(key=lambda x: x[2])
        
        # Remove lowest relevance items until we have space
        while self.total_tokens + tokens_needed > self.max_tokens and self.contents:
            # Don't remove items more relevant than the new content
            if self.contents[0][2] >= min_relevance and len(self.contents) > 1:
                # Try the next item
                self.contents = [self.contents[0]] + sorted(self.contents[1:], key=lambda x: x[2])
                continue
                
            removed_content, removed_tokens, removed_relevance = self.contents.pop(0)
            self.total_tokens -= removed_tokens
```

#### Step 9: Final Refactoring

```python
class ContextWindow:
    def __init__(self, max_tokens=None):
        self.total_tokens = 0
        self.contents = []
        self.max_tokens = max_tokens
        
    def add_content(self, content, tokens, relevance=0.0):
        """
        Add content to the context window.
        
        Args:
            content: The content to add
            tokens: The number of tokens in the content
            relevance: A relevance score (0-1) used for prioritization
            
        Raises:
            ValueError: If the content exceeds the maximum token limit
        """
        self._validate_content(tokens)
        self._ensure_space_available(tokens, relevance)
        self._add_content_item(content, tokens, relevance)
    
    def _validate_content(self, tokens):
        if self.max_tokens and tokens > self.max_tokens:
            raise ValueError(f"Content exceeds maximum token limit of {self.max_tokens}")
    
    def _ensure_space_available(self, tokens_needed, min_relevance=0.0):
        if not self.max_tokens:
            return
            
        if self.total_tokens + tokens_needed <= self.max_tokens:
            return
            
        self._remove_least_relevant_content(tokens_needed, min_relevance)
    
    def _remove_least_relevant_content(self, tokens_needed, min_relevance):
        # Sort by relevance (ascending)
        self.contents.sort(key=lambda x: x[2])
        
        # Remove lowest relevance items until we have space
        while self.total_tokens + tokens_needed > self.max_tokens and self.contents:
            # Don't remove items more relevant than the new content
            if self.contents[0][2] >= min_relevance and len(self.contents) > 1:
                # Try the next item
                self.contents = [self.contents[0]] + sorted(self.contents[1:], key=lambda x: x[2])
                continue
                
            removed_content, removed_tokens, removed_relevance = self.contents.pop(0)
            self.total_tokens -= removed_tokens
    
    def _add_content_item(self, content, tokens, relevance):
        self.total_tokens += tokens
        self.contents.append((content, tokens, relevance))
```

This playbook provides Devin with a comprehensive framework for implementing Test-Driven Development in "The Fall of Babylon" project. By following these guidelines, Devin can ensure high-quality, well-tested code that aligns with the project's architecture and development philosophy.