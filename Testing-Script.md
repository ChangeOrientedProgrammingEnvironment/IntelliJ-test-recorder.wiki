# Test Script

| Test Area     | Test          | Expected Results |
| ------------- |---------------| -----------------|
|   General Plugin   |  Load Plugin |  Status icon in the lower right visible |
|   Standard Launch Listener   | run a standard launch | REST Post to server.   |
|   Debug Launch Listener  | run a debug launch | REST Post to server.  |
|   Test Launch Listener  | launch all tests | REST Post to server.  |
|   Test Launch Listener  | launch single test | REST Post to server.  |
|  User Tagged Data   | launch any test | REST data should include username  |