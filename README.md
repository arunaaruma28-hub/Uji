// FlagBox.cs
using UnityEngine;
public class FlagBox : MonoBehaviour
{
    public int value = 1;
    public GameObject pickupEffect;

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            var player = other.GetComponent<PlayerController>();
            if (player != null)
            {
                player.AddScore(value);
                if (pickupEffect) Instantiate(pickupEffect, transform.position, Quaternion.identity);
                Destroy(gameObject);
            }
        }
    }
}
// PlayerController.cs (movement + score)
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    public float speed = 5f;
    private int score = 0;
    void Update()
    { float h = Input.GetAxis("Horizontal");
        float v = Input.GetAxis("Vertical");
        Vector3 dir = new Vector3(h, 0, v);
        transform.Translate(dir * speed * Time.deltaTime, Space.World);
    }

    public void AddScore(int v)
    {
        score += v;
        Debug.Log("Score: " + score);
        // update UI via UIManager
    }
}
