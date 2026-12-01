aws configure set region eu-north1 --profile nebius_patrickcmd
aws configure set endpoint_url https://storage.eu-north1.nebius.cloud --profile nebius_patrickcmd

aws s3 ls --profile nebius_patrickcmd

# the course's prebuilt worker, pinned to a release tag
export WORKER_IMAGE=docker.io/mnrozhkov/santa-worker:v0.1.0
export BUCKET=agentic-consistent-media-generation
export RUN_ID=job-001

aws s3 cp assets/kids.csv s3://$BUCKET/inputs/kids.csv \
  --endpoint-url https://storage.eu-north1.nebius.cloud \
  --profile nebius_patrickcmd


aws s3 cp assets/kids.csv s3://$BUCKET/inputs/kids.csv \
  --profile nebius_patrickcmd


nebius ai job create --dry-run --name "$RUN_ID" --image "$WORKER_IMAGE" \
  --platform gpu-b300-sxm --preset 1gpu-24vcpu-346gb \
  --disk-size 500Gi \
  --preemptible --follows-spot-price \
  --timeout 2h --restart-policy never \
  --volume "$BUCKET:/data:rw:nebius_patrickcmd" \
  --container-command bash --args "-c 'python /app/batch_inference.py --kids /data/inputs/kids.csv --n 10 --out /data/runs/batch_inference/$RUN_ID --region eu-north1 --platform gpu-b300-sxm --preset 1gpu-24vcpu-346gb --billing preemptible'"


nebius ai job create --name "$RUN_ID" --image "$WORKER_IMAGE" \
  --platform gpu-b300-sxm --preset 1gpu-24vcpu-346gb \
  --disk-size 500Gi \
  --preemptible --follows-spot-price \
  --timeout 2h --restart-policy never \
  --volume "$BUCKET:/data:rw:nebius_patrickcmd" \
  --container-command bash --args "-c 'python /app/batch_inference.py --kids /data/inputs/kids.csv --n 100 --out /data/runs/batch_inference/$RUN_ID --region eu-north1 --platform gpu-b300-sxm --preset 1gpu-24vcpu-346gb --billing preemptible'"



nebius ai job get aijob-e04tpzf9g84agy6wvt
nebius ai job logs aijob-e04tpzf9g84agy6wvt --follow



aws s3 sync s3://agentic-consistent-media-generation-02/runs/batch_inference ./code/runs/batch_inference --profile nebius_patrickcmd

aws s3 ls --recursive s3://$BUCKET/runs/batch_inference/$RUN_ID/ \
  --endpoint-url https://storage.eu-west2.nebius.cloud \
  --profile nebius_patrickcmd

aws s3 rm --recursive s3://$BUCKET/runs/batch_inference/$RUN_ID \
  --endpoint-url https://storage.eu-west2.nebius.cloud \
  --profile nebius_patrickcmd