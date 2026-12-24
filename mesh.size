extends Node3D

func _ready():
    print("БЛОКФОЛЛ 3D запущен!")

    var ground = MeshInstance3D.new()
    var mesh = BoxMesh.new()
    mesh.size = Vector3(20, 1, 20)
    ground.mesh = mesh
    ground.position.y = -1
    add_child(ground)

    var camera = Camera3D.new()
    camera.position = Vector3(8, 8, 12)
    camera.look_at(Vector3.ZERO)
    add_child(camera)
    camera.current = true

    var light = DirectionalLight3D.new()
    light.rotation_degrees = Vector3(-45, -45, 0)
    add_child(light)
